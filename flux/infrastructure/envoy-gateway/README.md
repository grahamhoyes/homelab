# Envoy Gateway

This deploys [Envoy Gateway](https://gateway.envoyproxy.io/) with three Gateways, one for each way of reaching the cluster. Each Gateway gets its own Envoy deployment and Service.

| Gateway | Reachable From |
|---|---|
| `lan` | LAN (via MetalLB), and the tailnet via a subnet router |
| `tailscale` | Tailnet only, with custom domains |
| `cloudflare` | Public internet, through a Cloudflare Tunnel |

DNS records are managed by [external-dns](../controllers/external-dns/release.yaml). The `lan` and `tailscale` Gateways each have a wildcard record, published from an annotation on their Service. The `cloudflare` Gateway's routes get individual records instead (see below).

## LAN

The Service gets a MetalLB IP on the LAN. Routes don't get individual DNS records. Instead, a `*.hoyes.dev` wildcard points at the Gateway. Usage:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <service>
  namespace: <namespace>
spec:
  parentRefs:
    - name: lan
      namespace: envoy-gateway-system
  hostnames:
    - <service>.hoyes.dev
  rules:
    - backendRefs:
        - name: <service>
          port: 80
```

## Tailscale

This exposes services on the tailnet at `*.ts.hoyes.dev` with real TLS certificates, instead of MagicDNS names. How it works ([gateway-tailscale.yaml](./config/gateway-tailscale.yaml)):

- The Gateway's `EnvoyProxy` gives its Service `loadBalancerClass: tailscale`, so the [Tailscale operator](https://tailscale.com/kb/1236/kubernetes-operator) creates a proxy for it on the tailnet.
- An external-dns annotation on the Service creates a public `*.ts.hoyes.dev` wildcard A record pointing to the proxy's tailnet IP. Anyone can resolve it, but the IP is only reachable from the tailnet.
- The listener uses a wildcard certificate for `*.ts.hoyes.dev` from cert-manager, using a DNS-01 challenge since Let's Encrypt can't reach the tailnet.

Routes don't get individual DNS records or need any annotations:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <service>-tailscale
  namespace: <namespace>
spec:
  parentRefs:
    - name: tailscale
      namespace: envoy-gateway-system
  hostnames:
    - <service>.ts.hoyes.dev
  rules:
    - backendRefs:
        - name: <service>
          port: 80
```

## Cloudflare

This exposes services to the public internet through a Cloudflare Tunnel, without opening any ports. Cloudflare Access policies can be put in front of them. How it works ([gateway-cloudflare.yaml](./config/gateway-cloudflare.yaml)):

- The Gateway's `EnvoyProxy` gives its Service `type: ClusterIP`, so it isn't reachable from outside the cluster.
- [cloudflared](../controllers/cloudflare/README.md) runs a locally-managed tunnel with a single ingress rule, sending requests it receives for `*.hoyes.dev` to that Service over plain HTTP. TLS terminates at Cloudflare's edge.
  - The `*.hoyes.dev` hostname means `cloudflared` will accept that hostname, not that all requests under that DNS wildcard go there. `*.hoyes.dev` is still routed to the [LAN Gateway](#lan).
- A `ClientTrafficPolicy` makes Envoy trust the `X-Forwarded-For` and `X-Forwarded-Proto` headers from cloudflared. Otherwise, Envoy would set `X-Forwarded-Proto: http` (the scheme of its connection to cloudflared), and apps behind it would think they're being served over HTTP. A `NetworkPolicy` only allows cloudflared to connect, so other pods can't forge those headers.
- The Gateway is labelled `hoyes.dev/external-dns: "true"`. external-dns (with the `gateway-httproute` source and `--gateway-label-filter`) only publishes routes on Gateways with that label.
- The Gateway's target annotation is `hoyeslab-tunnel.hoyes.dev`, a CNAME to `<tunnel ID>.cfargotunnel.com` created during tunnel setup. Each route hostname gets a CNAME to it, thus bypassing the wildcard record for the LAN Gateway.

Routes must enable Cloudflare proxying themselves, since external-dns only reads the target annotation from Gateways:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <service>-public
  namespace: <namespace>
  annotations:
    external-dns.kubernetes.io/cloudflare-proxied: "true"
spec:
  parentRefs:
    - name: cloudflare
      namespace: envoy-gateway-system
  hostnames:
    - <service>.hoyes.dev
  rules:
    - backendRefs:
        - name: <service>
          port: 80
```

Access policies are configured in the Cloudflare Zero Trust dashboard (Access > Applications), for the route's hostname.

## Dependencies

Wired up in [`ks.yaml`](ks.yaml):

- `cert-manager-config`: the Gateway certificates use the `letsencrypt` ClusterIssuer

Not wired up, but needed at runtime:

- tailscale: the `tailscale` Gateway's Service uses `loadBalancerClass: tailscale`
- cloudflare: the `cloudflare` Gateway is reached through the Cloudflare Tunnel
- external-dns: publishes the Gateways' DNS records

Since these aren't wired up, the Gateways can be created before those components are running, for example on a fresh cluster. That's harmless: the `tailscale` Gateway's Service stays pending until the Tailscale operator exists, the `cloudflare` Gateway gets no traffic until the tunnel is up, and DNS records appear once external-dns runs.
