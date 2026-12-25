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

[`infrastructure/`](infrastructure/) is a catalogue of components. Each has a `ks.yaml` with its Flux Kustomizations, including the dependencies it can't be applied without. Dependencies that only matter at runtime are documented in its README instead.

- A component with one Flux Kustomization keeps its manifests next to `ks.yaml`. Its `kustomization.yaml` must not list `ks.yaml`, or it would apply itself.
- A component that needs several splits its manifests into `crds/`, `app/` and `config/`.

A cluster runs a component by listing its `ks.yaml` in `clusters/<cluster>/infrastructure/kustomization.yaml`. Cluster-specific values come from the cluster's `cluster-vars` ConfigMap.

Apps depend on the `infrastructure` Kustomization, which is ready once the cluster's core components are. Apps that need an optional component (like `intel-device-plugins`) also depend on it directly.

Some components are still in the older `infrastructure-controllers` and `infrastructure-configs` Kustomizations ([#418](https://github.com/grahamhoyes/homelab/issues/418)).

### Moving or Renaming a Flux Kustomization

The old parent prunes it, along with everything it applied. To avoid that, first add the `kustomize.toolkit.fluxcd.io/prune: disabled` annotation to it and let that reconcile. Remove the annotation after the move.
