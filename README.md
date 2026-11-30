# `cert-manager`

Zarf package for [cert-manager](https://cert-manager.io), the Kubernetes certificate controller. It tracks the upstream [jetstack cert-manager chart](https://quay.io/repository/jetstack/charts/cert-manager) (OCI), installs the CRDs via the chart, and is built for air-gapped clusters bootstrapped with Zarf.

## Build

```sh
zarf package create --confirm . --flavor upstream
```

Published automatically on every push to `main` as `oci://ghcr.io/colonel-byte/zarf/cert-manager`, signed with the org cosign key. A `v*` tag publishes an additional stable tag.

## Deploy

```sh
zarf package deploy oci://ghcr.io/colonel-byte/zarf/cert-manager \
  --key https://raw.githubusercontent.com/colonel-byte/.github/refs/heads/main/cosign.pub \
  --confirm
```

The chart installs with its defaults plus `crds.enabled: true` into the `cert-manager` namespace. Issuers (`ClusterIssuer`/`Issuer`) are deliberately out of scope; create them after deploy for your CA or ACME setup.

### Deploy-time overrides

The package exposes a Zarf values surface, defaulted in [`values/zarf-values.yml`](values/zarf-values.yml). `scheduling.tolerations` and `scheduling.affinity` apply to all four cert-manager workloads (controller, webhook, cainjector, startupapicheck). Override by merging a file over the defaults:

```yaml
# overrides.yml
scheduling:
  tolerations:
    - key: node-role.kubernetes.io/infra
      operator: Exists
      effect: NoSchedule
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: node-role.kubernetes.io/infra
                operator: Exists
```

```sh
zarf package deploy oci://ghcr.io/colonel-byte/zarf/cert-manager --values overrides.yml ...
```

Scalars can also be set inline with `--set-values <key.path>=<value>`.

## What it needs off the cluster

Nothing at deploy time - all images and the chart ship inside the package. ACME issuers you create afterwards (e.g. Let's Encrypt) need outbound HTTPS and, for HTTP-01/DNS-01 solvers, the reachability those challenges require.

## Check before you deploy

- No pre-existing cert-manager install outside Zarf's control: `kubectl get crd certificates.cert-manager.io` should return `NotFound`.
- The `cert-manager` namespace is free or already owned by this release: `kubectl get ns cert-manager`.

## Gotchas

- CRDs are installed by the chart (`crds.enabled: true`) and by default kept on uninstall; removing the package does not delete `Certificate`/`Issuer` resources or their CRDs.
- Upgrades that skip more than one minor version are unsupported upstream - let renovate walk the versions rather than jumping.
- The webhook must be ready before issuers or certificates apply cleanly; deploy this package before anything that creates cert-manager resources.

## Layout

| Path                   | What lives there                                                        |
| ---------------------- | ----------------------------------------------------------------------- |
| `zarf.yaml`            | The package: metadata, images component, chart component                |
| `common/zarf.yaml`     | The chart itself, as an importable `ZarfComponentConfig`                |
| `values/`              | Helm values: `base.yml` shared, one file per flavor                     |
| `.github/hack/zarf.sh` | Regenerates the images list from `zarf dev find-images` on renovate PRs |
