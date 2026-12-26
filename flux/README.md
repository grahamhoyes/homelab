# Deployment with Flux

I use [Flux](https://fluxcd.io/) to manage deploying almost everything to the k3s cluster created with the [Ansible playbooks](../ansible/). The exception is cilium, kube-vip, and MetalLB, which are installed by the playbook as part of the cluster creation process.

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

## Clusters

[`clusters/`](clusters/) has a folder for each cluster, bootstrapped with Flux (above). Those folders are the root flux `Kustomization` for the cluster.

Each cluster typically has the following resources:
- An infrastructure Kustomize (not Flux) Kustomization that lists the `ks.yaml`s of the cluster's infrastructure (see [below](#infrastructure)).
  - An [`infrastructure` gate Kustomization](clusters/hoyeslab/infrastructure/gate.yaml) becomes ready once core infrastructure is ready, which apps can depend on for simplicity.
- `cluster-vars` ConfigMap which contains cluster-specific values, like the domain. Infrastructure components that need value substitution use `postBuild.substiteFrom` in their `ks.yaml`.
- An `apps` Kustomization, pointing at `flux/apps/<cluster>` for all user-facing (non-infrastructure) applications that cluster runs.
- Optionally, other repositories to deploy from. `hoyeslab` uses [`homelab-private`](clusters/hoyeslab/homelab-private/), which is structured similarly to this repo and has some private / experimental deployments.

## Infrastructure

[`infrastructure/`](infrastructure/) has the components that apps rely on, like gateways, certificates, storage, etc. Each component has a `ks.yaml` with its Flux Kustomizations, which may depend on other components for installation. Dependencies that only matter at runtime are documented in the component's README.

Components are structured as follows:

- A component with one Flux Kustomization (for example, [1Password](infrastructure/1password/)) has its manifests next to `ks.yaml`.
- A component that needs multiple Flux Kustomizations (for example, [Envoy Gateway](infrastructure/envoy-gateway/)) has a folder for each one. This is to separate CRDs, a controller, and its configs into `crds/`, `app/`, and `config/` kustomizations that can depend on each other in turn.

Each cluster has an [`infrastructure` gate Kustomization](clusters/hoyeslab/infrastructure/gate.yaml) which is ready once the cluster's core infrastructure is ready. Most apps can depend on that Kustomization for simplicity rather than listing everything.  Apps that rely on less common infrastructure (eg [intel-device-plugins](./infrastructure/intel-device-plugins)) must specify those as dependencies directly.

## Apps

[`apps/`](apps/) has everything else I run, in a folder for each cluster, then grouped by namespace. Most apps have their own `ks.yaml`, similar to infrastructure components.

Apps depend on the `infrastructure` Kustomization, which is ready once the cluster's core components are. Apps that need an optional component (like Jellyfin, which needs `intel-device-plugins`) also depend on it directly.
