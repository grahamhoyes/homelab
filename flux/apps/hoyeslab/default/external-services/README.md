# Kubernetes Routes for External Services

I have a number of things that run outside of Kubernetes:

- Various Raspberry Pis
    - Octoprint
    - Low-power jump node if everything else breaks
- VMs running on the proxmox cluster that hosts Kubernetes and on my Synology NAS
    - Home Assisant
    - A bunch of random test VMs
    - The VMs running Kubernetes itself (see the [ansible directory](/ansible/) that creates them), which aren't relevant for this discussion
- Docker containers running on my Synology NAS

Most of these I want to be easily accessible on my local network, with the following requirements:

1. Accessible from a subdomain of `hoyes.dev`
2. DNS records don't have to be created for every service.
    - This effectively mandates that there be a reverse proxy that captures `*.hoyes.dev`
    - The main reasons for this are convienence (DNS propagation is annoying) and to avoid leaking the names of services I run over public DNS (I don't want to rely on a private DNS server)
3. Uses a wildcard SSL certificate
    - Also to avoid leaking the names of services to the certificate transparency logs

I previously accomplished this by:

- Pointing `*.hoyes.dev` to the local IP of my NAS
- Using the Synology reverse proxy application to route hostnames to either ports of docker containers or other devices on the network
- Running [acme.sh](https://github.com/acmesh-official/acme.sh) in a cronjob on the NAS to issue a wildcard SSL cert

I've done something similar in other locations using [Nginx Proxy Manager](https://nginxproxymanager.com/) as well, which is easier to use and handles the SSL directly. I'm sure Caddy would be great too.

Now that I have a bunch of services here in Kubernetes, I route `*.hoyes.dev` to the Load Balancer IP of the `lan` [Envoy Gateway](/flux/infrastructure/envoy-gateway/README.md). That saves me from having to deal with External DNS (which violates requirement #2), and I get greater redundancy by way of the cluster vs doing it only on my NAS.

Note: Obviously configuring these records here violates the constrant of not leaking the names of all services I run. The ones in this repo I don't care about, and the rest are configured via a separate private repository (added to flux [here](/flux/clusters/hoyeslab/homelab-private/)).

## Configuring Routes

HTTPRoutes are normally backed by Services. Services typically use a selector to select a set of pods, or are of type `ExternalName` which can route to external DNS records (basically a CNAME). To configure IP addresses ourselves, we go one layer deeper and manually create an [EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) that's normally created automatically be a Service.

We can create the resources for an external service running at `192.168.1.2` on port `1234` as follows:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myservice-proxy
  namespace: default
spec:
  ports:
    - name: http        # Port name the service exposes. Must match the port name in the EndpointSlice.
      port: 80          # Port number the service exposes
      targetPort: http  # Target port in the EndpointSlice (can be name or number)
      protocol: TCP

---

apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: myservice-proxy
  namespace: default
  labels:
    kubernetes.io/service-name: myservice-proxy
addressType: IPv4
ports:
  - name: http          # Port name, must match the Service above
    port: 1234          # Actual port of the thing we're proxying to
    protocol: TCP
endpoints:
  - addresses:
      - "192.168.1.2"   # IP address of the thing we're proxying to

---

apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: myservice-proxy
  namespace: default
spec:
  # TLS is terminated by the Gateway, using its wildcard certificate
  parentRefs:
    - name: lan
      namespace: envoy-gateway-system
  hostnames:
    - myservice.hoyes.dev
  rules:
    - backendRefs:
        - name: myservice-proxy
          port: 80      # Port number in the Service
```

## Helm Chart

For convienence, I wrapped all of this into the [external-service-proxy helm chart](/charts/external-service-proxy/). The above example can be configured by supplying these values:

```yaml
services:
  myservice:
    ip: 192.168.1.2
    port: 1234
    domain: myservice.hoyes.dev

httpRoute:
  parentRefs:
    - name: lan
      namespace: envoy-gateway-system
```

To use an Ingress instead of a Gateway and HttpRoute, remove the `httpRoute` section and specify an ingress class and TLS certificate (which must exist in the target namespace):

```yaml
ingress:
  className: traefik
  tls:
    secretName: hoyes-dev-tls
```
