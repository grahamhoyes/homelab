# Envoy Gateway

This deploys [Envoy Gateway](https://gateway.envoyproxy.io/) with three Gateways, one for each way of reaching the cluster. Each Gateway gets its own Envoy deployment and Service.

| Gateway | Reachable From |
|---|---|
| `lan` | LAN (via MetalLB), and the tailnet via a subnet router |
| `tailscale` | Tailnet only, with custom domains |
| `cloudflare` | Public internet, through a Cloudflare Tunnel |

DNS records are managed by [external-dns](../controllers/external-dns/release.yaml) with the `gateway-httproute` source. It only publishes routes on Gateways labelled `hoyes.dev/external-dns: "true"` (`tailscale` and `cloudflare`), and uses each Gateway's `external-dns.kubernetes.io/target` annotation as the target for its routes' records.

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

This exposes services on the tailnet at custom domains with real TLS certificates, instead of MagicDNS names. How it works ([gateway-tailscale.yaml](./config/gateway-tailscale.yaml)):

- The Gateway's `EnvoyProxy` gives its Service `loadBalancerClass: tailscale`, so the [Tailscale operator](https://tailscale.com/kb/1236/kubernetes-operator) creates a proxy for it on the tailnet.
- An external-dns annotation on the Service creates `hoyeslab-envoy-tailscale.hoyes.dev`, a public A record pointing at the proxy's tailnet IP. Anyone can resolve it, but the IP is only reachable from the tailnet.
- The Gateway's target annotation points at that record, so each route hostname gets a CNAME to it.
- The listeners use wildcard certificates for `*.ts.hoyes.dev` and `*.hoyes.dev` from cert-manager, using a DNS-01 challenge since Let's Encrypt can't reach the tailnet.

Routes don't need any annotations. Hostnames can be under `*.ts.hoyes.dev` or `*.hoyes.dev`:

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
