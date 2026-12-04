# Generic Service Chart

| | |
| --- | --- |
| Status | `Draft` |
| Repos | my-insaeng/insaeng-platform, my-insaeng/insaeng-infra |
| Created | 2026-12-04 |
| Updated | 2026-12-04 |

## Problem statement

[plans/platform/service-template.md](service-template.md) gave each service its own Helm chart, published next to its image. Every service would fork the same Deployment, probes and security settings, a chart fix would need a PR in every service repo, and a release would need a cross-repo token to bump the deployed version in insaeng-platform. Reviewing [insaeng-service-template#24](https://github.com/my-insaeng/insaeng-service-template/pull/24), the owner decided that service repos ship only an image, and one generic, versioned chart in insaeng-platform deploys every service.

## Goals

- `charts/service/` in insaeng-platform renders a service from short values, and its CI runs `helm lint`, `helm template` and `kubeconform -strict`.
- Merging a chart version bump publishes `oci://ghcr.io/my-insaeng/charts/service:<version>`, and a published version is never overwritten.
- A service is deployed by adding `apps/<service>/` and one Flux Kustomization in insaeng-platform, with nothing in the service repo but its image.
- A new `v*` image in GHCR reaches the cluster through a Flux commit to insaeng-platform, with no token in any service repo.
- The runtime contract is written once, in the chart README, and the chart's defaults match it.

## Non-goals

- Routes (Ingress, IngressRoute, HTTPRoute), PDBs, NetworkPolicies, autoscaling, workers or CronJobs in the first chart version.
- Per-environment overlays. There is one cluster, `ash1`.
- Moving existing infrastructure (Traefik, cert-manager, OpenShell) onto the chart.
- An example deployment in the cluster. The first real service adds the first `apps/` entry.
- Signing service images. Nothing in the cluster would verify them without an admission controller.
- Removing the chart files from the template. It never merged one ([insaeng-service-template#14](https://github.com/my-insaeng/insaeng-service-template/issues/14) is closed as not planned).

## Design

```mermaid
flowchart LR
  subgraph svc["service repo"]
    tag["tag v*"] --> release["release workflow"]
  end
  release -- GITHUB_TOKEN --> img[("ghcr.io/my-insaeng/#lt;service#gt;")]
  subgraph platform["insaeng-platform"]
    chart["charts/service/"]
    apps["apps/#lt;service#gt;/<br/>namespace, OCIRepository,<br/>HelmRelease, Secret, ImagePolicy"]
    pgdir["infrastructure/postgres/<br/>role, Database"]
  end
  chart -- "chart release on version bump" --> chartreg[("oci://ghcr.io/my-insaeng/charts/service")]
  subgraph ash1["cluster ash1 (Flux)"]
    reflector["image-reflector-controller"]
    automation["image-automation-controller"]
    helm["helm-controller"]
    pod["#lt;service#gt; Deployment"]
    pg[("CNPG cluster postgres")]
  end
  img -- scan --> reflector --> automation
  automation -- "commit new tag (deploy key)" --> apps
  chartreg --> helm
  apps --> helm --> pod
  pgdir --> pg
  pod -- DATABASE_URL --> pg
```

### Runtime contract

Every image built from the template guarantees these, and the chart relies on them:

- It listens on `PORT`, default `3000`.
- `GET /healthz` reports liveness and `GET /readyz` readiness.
- It runs as UID and GID 1000, non-root, on a read-only root filesystem, with only `/tmp` writable.
- All configuration comes from environment variables, loaded from one Secret.
- It logs JSON to stdout, runs its migrations at start under a waiting advisory lock, and shuts down cleanly on `SIGTERM`.

The contract lives in the chart README in insaeng-platform, next to the templates that rely on it. Changing it means changing the README and releasing a new major chart version.

### Chart (`insaeng-platform/charts/service/`)

- **Starting point:** the templates in closed PR #24: Deployment, Service, ServiceAccount, helpers and values.
- **Changes from #24:**
  - `Chart.yaml` names the chart `service`, and `appVersion` is unused.
  - Names default to `.Release.Name`, so the HelmRelease name is the service name and `app.kubernetes.io/name` is the service, not `service`. `nameOverride` and `fullnameOverride` stay.
  - `image.repository`, `image.tag` and `existingSecret` are `required`, with no template defaults. An optional `image.digest` renders `repository:tag@digest`.
  - The security contexts, the `/tmp` volume, `PORT` and the probe paths are fixed in the templates rather than in values, because they are the contract. Probe timings stay in values.
- **Values a service sets:** `image`, `existingSecret`, `resources` and `replicaCount`, plus `env` for non-secret settings.
- **Opinionated:** a feature is added only when a second service needs it. Until then, a service-specific object (an IngressRoute, say) is a plain manifest in `apps/<service>/`. Adding a feature is a minor version, and changing or removing a value is a major one. A service that outgrows the chart ships its own.
- **CI (`.github/workflows/chart.yml`):** on changes under `charts/`, it runs `helm lint --strict`, then `helm template` with each `charts/service/ci/*-values.yaml` piped to `kubeconform -strict`. It fails a PR that changes the chart without bumping `version`.
- **Release:** on push to `main`, if the `Chart.yaml` version isn't in GHCR yet, a job with `packages: write` runs `helm package` and `helm push` to `oci://ghcr.io/my-insaeng/charts` with `GITHUB_TOKEN`.
- **Signing:** the same job, with `id-token: write`, signs the pushed chart keylessly with cosign. Each service's OCIRepository verifies it with `verify.provider: cosign`, matching the GitHub Actions OIDC issuer and the insaeng-platform release workflow as the subject.
- **README:** the runtime contract, the values, and an example `apps/<service>/` entry, in place of a deployed example.

### Service deployment (`insaeng-platform/apps/<service>/`)

- `namespace.yaml`: the `<service>` namespace.
- `ocirepository.yaml`: `oci://ghcr.io/my-insaeng/charts/service`, pinned by tag and digest, with the Helm layer selector the existing OCIRepositories use and cosign verification.
- `helmrelease.yaml`: `chartRef` to that OCIRepository, and values for image, `existingSecret: <service>-env`, resources and replicas. The image tag and digest carry `$imagepolicy` markers.
- `env.sops.yaml`: the `<service>-env` Secret, holding `DATABASE_URL` and any other secrets.
- `image.yaml`: the ImageRepository and ImagePolicy (below).
- `kustomization.yaml`: the resources above, plus the `storage-quota` component set to zero, since services are stateless.
- `clusters/ash1/<service>.yaml`: a Flux Kustomization for `./apps/<service>` with `dependsOn: postgres`, SOPS decryption, `prune` and `wait`, like the infrastructure ones. One Kustomization per service keeps each service's health separate.

### Database

- The database side stays in `infrastructure/postgres/`, following the `auth` pattern: a managed role and `pg_hba` lines in `cluster.yaml`, a `<service>-db` basic-auth SOPS Secret, and `database-<service>.yaml`. A CNPG Database must live in the Cluster's namespace, and roles and `pg_hba` are fields of the Cluster, so they can't move into `apps/<service>/`.
- CNPG generates its `-app` Secret, with a `uri` key, only for the cluster's bootstrap database, and in the `postgres` namespace, where a service pod can't reference it. So the chart has no database values. The service's own `<service>-env` Secret holds `DATABASE_URL=postgresql://<service>:<password>@postgres-rw.postgres.svc:5432/<service>`.
- The password is therefore in two SOPS files, the role Secret and `<service>-env`. The owner accepted that for now, over adding a reflector or External Secrets.

### Image automation

- **Controllers:** the FluxInstance adds `image-reflector-controller` and `image-automation-controller` to `components`.
- **Per service:** an ImageRepository scans `ghcr.io/my-insaeng/<service>`, and an ImagePolicy picks the newest semver tag, with digest reflection on so the digest is pinned too, matching how insaeng-platform pins every image.
- **Write-back:** one ImageUpdateAutomation in `flux-system` updates the `$imagepolicy` setters under `./apps` and pushes to `main`. The FluxInstance's own sync is anonymous HTTPS, so the automation uses a second GitRepository authenticated by an SSH deploy key with write access to insaeng-platform only, stored as a SOPS Secret.
- **No cross-repo token:** a service release only pushes to its own GHCR package with its own `GITHUB_TOKEN`.
- **Public packages:** service images and the chart are public, like their repos, so neither the kubelet nor the ImageRepository needs a pull secret. An image holds the same compiled code as its public repo, and configuration comes only from the Secret, so it carries no secrets. A service with a private repo would get a private image, a GHCR pull secret in its namespace and a `secretRef` on its ImageRepository; the chart already takes `imagePullSecrets`.
- **Comments rule:** insaeng-platform's `CLAUDE.md` bans comments except tool directives, so `$imagepolicy` markers are added to its allowed list.

### Chart upgrades

Each service pins its own chart version in its OCIRepository, so services move to a new chart one at a time. Dependabot doesn't read Flux OCIRepository refs, so Renovate's Flux manager opens one bump PR per service. It is enabled only for `ghcr.io/my-insaeng/charts/service` under `apps/`, so it never competes with image automation or with Dependabot's Actions updates.

Renovate runs as the hosted GitHub app. GitHub has no API to create a third-party app's installation, so the owner installs it on the org once, for selected repositories only. After that, insaeng-infra's `stacks/foundation/github` Terraform stack owns which repos it covers, with a `github_app_installation_repositories` resource that lists only insaeng-platform.

## Alternatives considered

- **A chart in each service repo (closed PR #24):** every service forks the same templates, a chart fix needs a PR per repo, and releases need a cross-repo token. Rejected by the owner.
- **A shared Kustomize base with per-service overlays:** there is no version to pin, so a base change rolls every service at once and services can't migrate one at a time. Overlay patches are also more verbose than chart values. A versioned chart lets each service pin and bump on its own.
- **A floating semver range on each OCIRepository:** Flux would pick up new charts without a commit, but a chart release would still roll every service at once.
- **An upstream generic chart (for example bjw-s app-template):** a large values surface that doesn't enforce the runtime contract.
- **The chart in insaeng-service-config:** that repo holds npm packages. The chart's only consumer is Flux in insaeng-platform, and keeping them together lets a chart change land with its first user.
- **Service release workflows committing the new tag into insaeng-platform:** every service repo would hold a write token for the platform. Flux image automation needs one deploy key, in the platform only.
- **A GitHub App instead of a deploy key for Flux pushes:** short-lived tokens, but an App, its key and its installation to manage for one repo. A deploy key is enough while `main` has no ruleset.
- **Mapping the CNPG `-app` Secret to `DATABASE_URL` in the chart:** CNPG creates it only for the bootstrap database, in another namespace.
- **The contract in the canonical `ARCHITECTURE.md` in insaeng-service-config:** the owner chose the chart README, next to the templates that rely on it.
- **Private images with pull secrets:** a credential per namespace and per ImageRepository, for code that is already public.
- **Bumping chart versions by hand:** easy to forget, so services drift behind the chart.
- **Running Renovate ourselves, as a Flux CronJob or a scheduled Action:** each adds a GitHub credential and a workload or workflow to keep upgraded, just to bump one chart ref. With the hosted app, only the first install is manual: its repo list is in Terraform and its configuration in `renovate.json`.
- **A deployed example service (`apps/service-template/`):** it would run a template, with its own database, only to show the layout. The README example does that without a deployment.

## Ticket breakdown

| Ticket | Repo | Scope | Size | Depends on | Issue |
| --- | --- | --- | --- | --- | --- |
| T1 | platform | `charts/service/` from PR #24 with the changes above, `ci/` values files, and a README with the runtime contract, the values and an example `apps/<service>/` entry | ~280 lines / 8 files | — | not filed |
| T2 | platform | Chart CI workflow: lint, template piped to kubeconform `-strict`, version-bump check | ~100 lines / 1 file | T1 | not filed |
| T3 | platform | Chart release workflow: package, push a new version to `oci://ghcr.io/my-insaeng/charts`, and sign it keylessly with cosign | ~100 lines / 1 file | T2 | not filed |
| T4 | platform | Image automation: enable the two controllers in the FluxInstance, a write GitRepository with a SOPS deploy key, an ImageUpdateAutomation over `./apps`, and `$imagepolicy` markers allowed in `CLAUDE.md` | ~80 lines / 5 files | — | not filed |
| T5 | infra | `stacks/foundation/github`: a `github_app_installation_repositories` resource limiting the Renovate installation to insaeng-platform | ~20 lines / 2 files | — | not filed |
| T6 | platform | `renovate.json`: the Flux manager for `apps/**`, enabled only for `ghcr.io/my-insaeng/charts/service` | ~30 lines / 1 file | T3, T5 | not filed |

## Open questions

- **Protected `main`:** if insaeng-platform `main` gets a ruleset, the deploy key must be a bypass actor, or Flux pushes to a branch and opens PRs. The owner decides when the ruleset is added.
