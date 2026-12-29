# Silo

[Silo](https://github.com/Silo-Server/silo-server) is a self-hosted media server
with a Jellyfin-compatible API. It runs as two controllers:

- **`silo`** (Deployment, pinned to `k3sv`): the core server. It holds all state
  (postgres, dragonfly) and serves the web UI and API.
- **`transcode`** (StatefulSet, GPU via DRA): a stateless transcode node. It gets
  its configuration from the core over HTTP and never touches the database.

Both pods are locked down with `CiliumNetworkPolicy` resources rendered from
`networkpolicies` in [helmrelease.yaml](./helmrelease.yaml). This README explains
what those policies allow and why.

## Exposure

| Hostname | Gateway | Backend port | Audience |
| --- | --- | --- | --- |
| `silo.${CLUSTER_DOMAIN}` | `envoy-external` (Cloudflare tunnel) | 8080 | Internet |
| `jellyfin.${CLUSTER_DOMAIN}` | `envoy-internal` | 8096 | LAN only |

On the public route, everything under `/api/internal` gets a plain-text 404 from
the gateway, via the `silo-block-internal` `HTTPRouteFilter` in
[httproutefilter.yaml](./httproutefilter.yaml). That prefix is the transcode node
API: transcode reaches it inside the cluster through the `silo` Service, never
through a gateway. Envoy normalizes paths before matching, so `//api/internal`,
`/api/%69nternal`, `/api/./internal` and the like are blocked too. `/api%2Finternal`
gets a 307 redirect to the decoded path, which is then blocked.

gatus-sidecar builds its probe URL from the route's first path match, which is
the block rule. Without an override Gatus would probe `/api/internal` and alert
on the 404. The route's `gatus.home-operations.com/endpoint` annotation sets
`path: /api/v1/health` to prevent this.

The metrics port (9091) has no route.

### Direct connections

Native Silo clients can stream straight from the server over QUIC (UDP 8094)
instead of through Cloudflare. Sign-in and signaling still use
`silo.${CLUSTER_DOMAIN}`. There is no relay: if UDP does not get through, clients
fall back to Cloudflare unless their policy is direct-only.

The path is WAN UDP 8094 -> router port-forward -> `silo-direct` LoadBalancer
(`SVC_SILO_DIRECT`) -> silo pod. Two parts live outside this repo:

- **Router:** forward WAN UDP 8094 to `SVC_SILO_DIRECT` port 8094. Silo advertises
  the port it binds, so keep the number the same everywhere.
- **Silo admin settings, network, direct connections:** add `<WAN name or IP>:8094`
  as an announced endpoint. The name must resolve to the WAN address, not to a
  Cloudflare-proxied record. Outbound NAT rewrites the pod's source port, so the
  port STUN discovers is not the forwarded one.

The Service uses `externalTrafficPolicy: Local`, so only the node running silo
(`k3sv`) advertises the address. The router must have `k3sv` configured as a BGP
neighbor, or the address is unreachable.

Direct connections reach the native router without passing through the gateway,
so the `/api/internal` block above does not apply to them. Only enrolled devices
can connect, and those endpoints still authenticate their callers.

## Ports

| Port | Pod | Purpose |
| --- | --- | --- |
| 8080 | silo | Web UI, native API, transcode node API |
| 8094/udp | silo | Direct connections (QUIC) |
| 8096 | silo | Jellyfin-compatible API |
| 9091 | silo | Prometheus metrics |
| 8080 | transcode | Node API (called by the core) and metrics |

## Policy: `silo`

### Ingress

| From | Port | Why |
| --- | --- | --- |
| transcode | 8080 | Node registration, config polling, reports and logs |
| `network` / `envoy-external` | 8080 | Public web UI and API |
| `internet` CIDR group | 8094/udp | Direct connections |
| `network` / `envoy-internal` | 8096 | LAN Jellyfin clients |
| `observability` / prometheus | 9091 | Metrics scrape |
| `downloads` / sonarr, radarr, bazarr | 8080 | Webhooks, item and library refresh |
| `downloads` / seerr | 8096 | Library sync, media-server login, dashbrr health checks |
| `default` / miru | 8080 | Session and history monitoring (API and websocket) |

### Egress

| To | Port | Why |
| --- | --- | --- |
| transcode | 8080 | Start and stop transcodes, list download artifacts |
| `dbms` / postgres (`kochhaus`) | 5432 | Main database |
| `default` / `silo-dragonfly-db` | 6379 | Cache and pub/sub |
| `downloads` / seerr | 80 | Seerr requests plugin |
| `internet` CIDR group | 443 | Metadata providers (TMDB, TheTVDB, theintrodb), plugin catalog (`raw.githubusercontent.com`), npm registry |
| `internet` CIDR group | 3478/udp, 19302/udp | STUN for direct connections (Cloudflare, Google defaults) |
| kube-dns | 53 | From the cluster-wide `allow-dns-egress` policy |

Internet egress uses the `internet` `CiliumCIDRGroup` (public IPv4 space only,
defined in `kubernetes/apps/base/kube-system/netpols/`), so a compromised silo
cannot reach anything on the LAN.

## Policy: `transcode`

| Direction | Peer | Port | Why |
| --- | --- | --- | --- |
| Ingress | silo | 8080 | Transcode control from the core |
| Ingress | `observability` / prometheus | 8080 | Metrics scrape |
| Egress | silo | 8080 | Config, reports, logs |
| Egress | kube-dns | 53 | From `allow-dns-egress` |

## How egress enforcement works

Cilium policies are **additive**: a packet is allowed if *any* policy that
selects the pod allows it. The cluster-wide `allow-cluster-egress` policy allows
all egress for every pod that does **not** have the label
`egress.home.arpa/custom-egress`. Without that label, the egress rules above
restrict nothing.

The label must be on the **pod**, so it goes under
`controllers.<name>.pod.labels`. `controllers.<name>.labels` only labels the
Deployment or StatefulSet, and policies never see it. Check with:

```bash
kubectl -n default get pods -l app.kubernetes.io/instance=silo -L egress.home.arpa/custom-egress
```

Both pods should show `true`.

## Things that look odd but are correct

- **No ingress rules for reply traffic.** Cilium tracks connections, so replies
  to an allowed egress connection (from postgres or dragonfly, for example) are
  allowed automatically.
- **Drops of outbound UDP to client addresses.** Silo probes the addresses its
  enrolled devices report. Only replies to clients that connected in on 8094 are
  allowed out, which is enough with the port forwarded.
- **Seerr is port 80, not 5055.** The `seerr` pod listens on 80, and Cilium
  matches the pod port after Service translation. Configure the Seerr plugin
  with `http://seerr.downloads.svc.cluster.local`, not the public
  `requests.${CLUSTER_DOMAIN}` hostname: that goes through `envoy-external`,
  which silo is not allowed to reach.
- **The miru rule has no namespace label.** A `CiliumNetworkPolicy` selector
  without a namespace matches only the policy's own namespace (`default`), which
  is where miru runs.

## Client IP and trusted proxies

`SILO_TRUSTED_PROXIES: 10.42.0.0/16` (the pod CIDR) makes silo read
`X-Forwarded-For` only from pods. Silo walks that header right to left and takes
the first untrusted address, so client-supplied entries are ignored, whether the
request comes through Cloudflare or straight to the LAN gateway.

Silo uses the client IP for sign-in throttling (known addresses get their own
attempt budget), per-IP rate limits, and the local/remote bitrate cap. Any pod
allowed to reach silo directly (see the ingress table) could set a forged client
IP, which is one more reason to keep that list short.

## Debugging drops

Hubble is not installed locally; run it through mise against a port-forward to
the relay:

```bash
kubectl -n kube-system port-forward svc/hubble-relay 4245:80 &

mise x aqua:cilium/hubble -- hubble observe --server 127.0.0.1:4245 \
  --namespace default --label app.kubernetes.io/instance=silo \
  --verdict DROPPED -f -o compact
```

Tips:

- The relay buffer holds only about a minute of flows cluster-wide, so start the
  watch *before* reproducing the problem.
- A drop to a `world` address in the pod CIDR (`10.42.x.x`) is a pod that no
  longer exists, usually right after a restart.
- ICMPv6 "port unreachable" to the kube-dns IPv6 service address is late DNS
  replies being rejected by the pod. It is harmless and happens cluster-wide.
- Drops of mDNS (`224.0.0.251:5353`) are silo's LAN discovery. They are
  intended.
- To see which hostnames silo resolved (and to what IPs), ask Cilium's DNS
  proxy on the node running the pod:

  ```bash
  kubectl -n kube-system exec <cilium-pod-on-node> -c cilium-agent -- \
    cilium-dbg fqdn cache list --endpoint <endpoint-id>
  ```
