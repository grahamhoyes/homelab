# Deployment with Flux

I use [Flux](https://fluxcd.io/) to manage deploying almost everything to the k3s cluster cleated with the [Ansible playbooks](../ansible/). The exception is cilium, kube-vip, and MetalLB, which are installed by the playbook as part of the cluster creation process.

## Bootstrapping

See the [Flux GitHub bootstrapping documentation](https://fluxcd.io/flux/installation/bootstrap/github/). To avoid storing a PAT in the cluster directly, Flux can be configured to generate a deploy key (which, for a homelab, doesn't make much of a difference).

```bash
# Set the Github PAT, in my case fetching from 1password
export GITHUB_TOKEN=$(op read "op://<vault>/<secret>/<field>")

flux bootstrap github \
  --token-auth=false \
  --read-write-key=true \
  --owner=grahamhoyes \
  --repository=homelab \
  --branch=main \
  --path=flux/clusters/hoyeslab \
  --personal \
  --author-email <optional email address>
```

After bootstrapping, a secret for 1Password must also be added to the cluster. Follow the readme in [infrastructure/1password/](infrastructure/1password/).

## Infrastructure Layout

[`infrastructure/`](infrastructure/) is a catalogue of components. Each component has:

- `ks.yaml`: its Flux Kustomizations, including the dependencies it can't work without (CRDs or objects it references by name), e.g. `envoy-gateway-config` depends on `cert-manager-config` for the `letsencrypt` ClusterIssuer
- Its manifests. A component with a single Flux Kustomization keeps them next to `ks.yaml`, and its `kustomization.yaml` must not list `ks.yaml` (the Kustomization would apply itself). A component that needs more than one, because CRDs or config must apply after the controller, splits them into `crds/`, `app/` and `config/`. Switching between the two only changes `path:`, so nothing is pruned.
- Dependencies that only matter at runtime, like which ingress class or load balancer class it uses, are documented in its README rather than wired up

A cluster runs a component by listing its `ks.yaml` in `clusters/<cluster>/infrastructure/kustomization.yaml`, which is applied by the `infrastructure-components` Kustomization. Cluster-specific values come from the cluster's `cluster-vars` ConfigMap, which every component Kustomization substitutes from.

The `infrastructure` Kustomization in `clusters/<cluster>/infrastructure/gate.yaml` is a gate: it applies nothing, and is ready once the core components are. Apps depend on it, and list optional components (like `intel-device-plugins`) individually, so a failing optional component only blocks the apps that use it.

### Moving a Flux Kustomization

When a Flux Kustomization moves to a different parent (for example, from `flux-system` to `infrastructure-components`), or is renamed, the old parent deletes it, and because it prunes, everything it applied goes too. Before the move, merge and reconcile a change that adds the `kustomize.toolkit.fluxcd.io/prune: disabled` annotation to the Kustomization and to the resources it applies, then make the move, then remove the annotation.

Some components are still in the older tiered `infrastructure-controllers` and `infrastructure-configs` Kustomizations ([#418](https://github.com/grahamhoyes/homelab/issues/418)).
