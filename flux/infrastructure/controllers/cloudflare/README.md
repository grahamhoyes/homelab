# Cloudflare Tunnel

This deploys a locally-managed [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), which forwards traffic to the `cloudflare` Envoy Gateway. See the [Envoy Gateway README](../../envoy-gateway/README.md) for how to expose a service through it.

The tunnel and its DNS record are created manually, once per cluster. `CLUSTER_NAME` and `CLUSTER_DOMAIN` below must match the values provided by the flux post-build substitution.

```bash
CLUSTER_NAME=hoyeslab
CLUSTER_DOMAIN=hoyes.dev
```

1. Log in to Cloudflare.

```bash
cloudflared tunnel login
```

2. Create the tunnel. This writes the credentials to `~/.cloudflared/<tunnel ID>.json`.

```bash
cloudflared tunnel create "${CLUSTER_NAME}"
```

3. Save the tunnel credentials to 1Password. The [OnePasswordItem](./tunnel-secret.yaml) turns the item into the secret cloudflared uses.

```bash
TUNNEL_ID=$(cloudflared tunnel list --name "${CLUSTER_NAME}" --output json | jq -r '.[0].id')

# The backslash in credentials\.json stops op treating the `.` as a section separator.
op item create \
  --vault Infrastructure \
  --category "API Credential" \
  --title "${CLUSTER_NAME} Cloudflare Tunnel" \
  "tunnel_name[text]=${CLUSTER_NAME}" \
  "tunnel_id[text]=${TUNNEL_ID}" \
  'credentials\.json[file]='"${HOME}/.cloudflared/${TUNNEL_ID}.json"
```

4. Create `<CLUSTER_NAME>-tunnel.<CLUSTER_DOMAIN>` as a CNAME to `<tunnel ID>.cfargotunnel.com`. This is used as a cleaner target for external-dns.

```bash
cloudflared tunnel route dns "${CLUSTER_NAME}" "${CLUSTER_NAME}-tunnel.${CLUSTER_DOMAIN}"
```
