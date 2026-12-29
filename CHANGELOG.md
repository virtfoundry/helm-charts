# Changelog

See [docs/project/changelog.md](docs/project/changelog.md) for the full release history (published on GitHub Pages).

## [Unreleased]

### Fixed

- `virtfoundry`: with `api.replicas > 1`, API pods wait 5s before stopping (`preStop` sleep, Kubernetes 1.30+), so requests are not sent to a pod that already closed its listener.
- bridge-keeper: VMs of the same tenant on the same node can reach each other again. Since 0.13.0 the tenant isolation rule also dropped traffic switched inside one bridge on nodes with `br_netfilter`. It now drops routed packets only and the keeper removes the old rule.

### Added

- `virtfoundry-crds`: `LoadBalancer` and `TargetGroup` CRDs, with the matching operator and API RBAC.
- `virtfoundry`: `api.multiReplica.enabled` (default `false`). With it and `api.replicas > 1`, the chart adds a PodDisruptionBudget (`minAvailable: 1`) and spreads API pods across nodes.
- `virtfoundry-operator`: `nodeLocalDNS` value (default `false`) passes `--node-local-dns` to the operator, so tenant namespaces can resolve names on clusters with NodeLocal DNSCache ([operator#88](https://github.com/virtfoundry/operator/pull/88)).
- `virtfoundry-crds`: `spec.tags` on `Disk`, `DiskSnapshot`, `InstanceSnapshot`, `SSHKey`, `User`, `Role`, `APIKey` and `VKSCluster`.
- **Metrics-server as an opt-in subchart** in `charts/virtfoundry/Chart.yaml`, pinned to `~3.12.0` and gated by `metrics-server.enabled` (`core.metrics-server.enabled` in `virtfoundry-platform`; default `false`). With `metrics-server.enabled=true` the dashboard **Cluster overview** reads real CPU and memory usage from `metrics.k8s.io`; without it the section reports usage as unavailable. Off by default because `v1beta1.metrics.k8s.io` is a fixed cluster-wide APIService and clusters that already run metrics-server (AKS / EKS / GKE, k3s, homelab installs) would get a second owner of it. The homelab / kind overlay (`values-kind.yaml`) enables the subchart and adds `--kubelet-insecure-tls` so it can scrape kind kubelets whose serving cert does not chain back to the cluster CA. Closes the cross-repo half of the dashboard Tier 2 rollout ([core#261](https://github.com/virtfoundry/core/pull/261)).
- `virtfoundry-operator`: permissions and image for the SSH relay pods of the next operator ([core#299](https://github.com/virtfoundry/core/issues/299)): read `pods` in the cluster, create and delete them in tenant namespaces only. `kubevirtGuard` now covers pods too: keep it enabled, since RBAC alone does not stop a stolen operator account from granting itself the same role in another namespace. Nothing changes with an older operator.

### Upgrade notes

- `api.replicas > 1` now fails to render unless `api.multiReplica.enabled=true`. `async: true` jobs, login throttle counters, console ticket single use and tenant/role caches are still per pod.
- A VM deploy with `security_group_ids` now answers 400 with operator reconcile (the default). The groups were ignored: they are [not enforced on VM networks yet](docs/guide/features/security-groups.md). With Terraform, read [Deploy a VM](docs/guide/terraform.md#deploy-a-vm) before removing the attribute from an existing VM.
- From a git clone, run `make deps` before `helm install` or `helm template`: the chart now declares a subchart.

## [0.13.0] - 2026-11-13

### Fixed

- bridge-keeper keeps the host FORWARD rules that make tenant isolation hold: DROP between tenant bridges (`-i vfb+ -o vfb+`), ACCEPT to and from them for egress. It re-sources `bridge-lib.sh` every cycle, so a ConfigMap update applies without restarting the pod ([#150](https://github.com/virtfoundry/helm-charts/pull/150), [#151](https://github.com/virtfoundry/helm-charts/pull/151)).

### Upgrade notes

- Set `platform.networking.isolated.bridge.address` to `""`: tenant bridges get their gateway from the NAD, and a fixed address on `virtfoundry-br0` makes the host route that CIDR through a bridge with no ports. The keeper does not remove an address that is already there; delete it once with `ip addr del`.
- Tenants that already share a VPC CIDR keep it; core only refuses new overlapping VPCs. Give each tenant a distinct CIDR before they run VMs on the same node.

### Changed

- Version aligned with the VirtFoundry 0.13.0 release.

## [0.12.0] - 2026-10-16

### Added

- API ClusterRole grants the two read-only rules behind the dashboard **Cluster overview** (core#255): `apiextensions.k8s.io/customresourcedefinitions` `get`/`list` (addons strip; the API lists CRDs metadata-only via `PartialObjectMetadataList`, so no OpenAPI schemas cross the wire) and `metrics.k8s.io/nodes` `get`/`list` (host usage bars; inert on clusters without metrics-server). Both are consumed through the discovery REST client, so `rbac_contract_test` in core cannot see them — they are listed under `dynamicClient` in core's `docs/rbac-contract.yaml`.
- Chart e2e has a `quickstart` scenario: it runs the install commands taken from [the quickstart](docs/guide/quickstart.md) on Kind, waits for the control plane, then runs the documented health check and logs in as `root`. A change to the docs or the charts that breaks the first-time path now fails CI.
- Docs: [Expose the UI and API](docs/guide/expose.md) (port-forward, Ingress, Gateway API, what the proxy must pass through) and [Security and credentials](docs/guide/security.md) (where the credentials live, how to change the root password, signing key rotation).
- `scripts/release/release.sh`: `bump X.Y.Z` opens the release PR in core, operator, vks, helm-charts and the org profile; `tag X.Y.Z` tags them in order and waits for each tag's workflows. It only rewrites known pin shapes and lists the other mentions of the old version for review ([Versioning](docs/project/versioning.md)).

### Fixed

- Configuration said credentials change when a new value is passed. A new `secrets.rootPassword` does not change the login password after the first start: the API only uses it to create `root`.
- `scripts/setup/multus.sh` installs Multus with a 256Mi memory limit instead of the upstream 50Mi (`MULTUS_MEMORY` overrides it). The thick daemon runs the delegate CNI inside its own cgroup; at 50Mi `cilium-cni` was evicted and re-read from disk (about 100k refaults per second) and pod sandboxes hung in `ContainerCreating` on a loaded node ([#144](https://github.com/virtfoundry/helm-charts/pull/144)). If you installed Multus another way, raise `kube-multus-ds` to 256Mi.

### Changed

- `charts/virtfoundry-operator` is now the only copy of the operator chart: the operator repository no longer carries one, and the drift gate is gone. The RBAC gate runs the operator's own check (ClusterRole against the kubebuilder markers) on this chart; the copy of that check kept here had fallen behind.
- VKS docs: the chart installs from OCI (`oci://ghcr.io/virtfoundry/charts/virtfoundry-vks`) instead of a git clone, with a prerequisite checklist, how to get the kubeconfig and use the cluster, what `networkRef` must be, and when the control-plane address is reachable.
- Quickstart: starts with who it is for and what you need (cluster, KubeVirt, Multus, CDI, StorageClass, `/dev/kvm`), a table of what was tested and what was not, and installs with one `virtfoundry-platform` release after the CRDs. The three separate releases are kept as an advanced option.
- Docs site redesigned (Geist type, navy header, the real logo) and the UI screenshots re-captured for the redesigned console, including a new Settings page shot ([#143](https://github.com/virtfoundry/helm-charts/pull/143)).

## [0.11.3] - 2026-10-07

### Changed

- Chart / image pins aligned with core/operator/vks **0.11.3** (core: VKS accepts the network display name, `/api/v1/healthz`).
- `virtfoundry-vks` sample and VKS guide use the Network CR name (`default-default`) in `networkRef`.

### Fixed

- The UI nginx sent `Host` without the port, so WebSocket upgrades (`/ws/events`, `/ws/console`) were rejected with 403 when the UI was served on a non-default port, such as the quickstart's `kubectl port-forward 8080:80`. It now keeps the port (`$http_host`); `scripts/ci/assert-ui-nginx-host.sh` guards it ([Troubleshooting](docs/guide/troubleshooting.md)).
- The UI and API pods now roll when their ConfigMaps change (checksum annotations). Before, `helm upgrade` changed the ConfigMap and left the pod running with the old file, because the nginx config is mounted with `subPath`.
- Quickstart: the health check URL is `/api/v1/healthz` (needs 0.11.3 or newer; `/health` on the UI address only returned the UI page), and the first-VM steps now say to create an SSH key first.
- `scripts/e2e/homelab-ui.py` works on a fresh install (creates a throwaway SSH key) and fails on WebSocket errors in the browser console.

## [0.11.2] - 2026-10-07

### Added

- `scripts/e2e/homelab-ui.py`: UI end-to-end on a live install (wizard deploy, post-deploy panel, Open VM, cleanup). It found that Copy ssh did nothing over plain HTTP (fixed in core 0.11.2).
- `scripts/ops/wait-settled.sh`: waits until pods, Deployments and (when installed) Argo CD Applications are ready, quiet for a minimum time. The release process now says to release one repository at a time and run it in between ([Versioning](docs/project/versioning.md)).

### Changed

- `scripts/setup/multus.sh` pins the Multus image to the immutable `v4.3.1-thick` digest instead of the moving `snapshot-thick` tag (override with `MULTUS_IMAGE`). [Troubleshooting](docs/guide/troubleshooting.md) explains how to pin an existing install.
- Chart / image pins aligned with core/operator/vks **0.11.2** (core: honest login page and Copy ssh over HTTP).

### Security

- `scripts/deploy/homelab.sh` no longer prints a fixed login and `scripts/docs/capture-ui-shots.py` reads the password from `VF_PASSWORD` instead of embedding one. The old value is in the Git history, so treat it as exposed and rotate it on any install that used it.

## [0.11.1] - 2026-10-07

### Added

- **Chart e2e** workflow: fresh install, umbrella install and the CRD migration from the 0.10.x operator chart on a Kind cluster (`scripts/ci/e2e-charts.sh`).
- Troubleshooting: the `helm install virtfoundry` post-install timeout without KubeVirt, and pods stuck in `ContainerCreating` from Multus throttling ([Troubleshooting](docs/guide/troubleshooting.md)).

### Changed

- UI screenshots refreshed for 0.11.0; dependency updates (GitHub Actions, mkdocs-material).
- Chart / image pins aligned with core/operator/vks **0.11.1**.

## [0.11.0] - 2026-10-07

### Added

- `charts/virtfoundry-crds`: the 16 `virtfoundry.io` CRDs in one chart, upgraded by `helm upgrade` and protected from `helm uninstall` and Argo CD prune. `make verify-crds-chart` gate. See [CRDs and upgrades](docs/guide/crds.md).
- `charts/virtfoundry-platform`: umbrella chart for the operator, core and optional VKS in one release. Kamaji is not a dependency. `make verify-platform-parity` gate.
- Docs: Kubernetes clusters (VKS), Terraform provider, Troubleshooting, CRDs and upgrades, split Networking/Storage configuration, copy-paste install; refreshed UI screenshots; mermaid, glightbox, breadcrumbs and cards.

### Changed

- **Breaking:** the `virtfoundry-operator` chart (mirror of virtfoundry/operator) and the VKS chart no longer ship CRDs. **Install `virtfoundry-crds` first**, then the operator. Existing installs adopt their CRDs once: see [CRDs and upgrades](docs/guide/crds.md).
- Chart / image pins aligned with core/operator/vks **0.11.0**.

## [0.10.0] - 2026-10-06

### Added

- Isolated bridge host address (`platform.networking.isolated.bridge.address`) and a unique public bridge IP per node.
- API ClusterRole can manage `vksclusters`.
- Operator VAP allowlist includes `ghcr.io/virtfoundry/` (VKS node image).
- Docs: operator recovery for legacy tenant namespaces; future umbrella chart design.
- CI: API roles checked against core's RBAC contract; operator chart drift check; `requireDigest` gate restored.

### Changed

- Operator chart synced from the upstream source of truth.
- Chart / image pins aligned with core/operator **0.10.0**.

### Security

- CodeQL, Scorecard, Dependabot (grouped monthly) and dependency review.

## [0.9.0] - 2026-10-01

### Added

- Instance CRD: `spec.powerState` for CRD-first Start/Stop; `cloudInitUserData` / `cloudInitSecretRef` sync from operator.
- Optional public bridge DHCP (`platform.networking.public.dhcp.enabled`); dnsmasq as root + `NET_BIND_SERVICE`.
- Operator ClusterRole sync for Network NAD and sshkeys; VAP / kubevirt mutate RoleBinding security slices.

### Changed

- Chart / image pins aligned with core/operator **0.9.0**.

### Security

- Pin chart CI actions and CDI/Multus URLs.

## [0.8.0] - 2026-09-28

### Changed

- Chart / image pins aligned with core **0.8.0** (UI day-2 polish). No chart schema change.

## [0.7.3] - 2026-09-25

### Fixed

- Control-plane NetworkPolicy DNS egress allows NodeLocalDNS (and any DNS on port 53), not only `kube-system` CoreDNS pods — fixes UI nginx CrashLoop (`host not found in upstream "virtfoundry-api"`) on Kubespray clusters.

## [0.7.2] - 2026-09-25

Security release: Restricted PSS pods, isolated networking default off, Ingress TLS-by-default, secrets fail-closed, CORS origins, CDI importer egress docs.

### Security

- Harden API/UI pods for Restricted PSS alignment (closes [#42](https://github.com/virtfoundry/helm-charts/issues/42)): `runAsNonRoot`, drop ALL caps, `seccompProfile: RuntimeDefault`, `readOnlyRootFilesystem` + emptyDir for `/tmp` (and nginx cache/run), resource requests/limits. UI dedicated SA with `automountServiceAccountToken: false`; Service stays `80→8080` via chart nginx ConfigMap. Control-plane NetworkPolicy enabled by default (tighten with `networkPolicy.allowedIngressNamespaces`). Residual: secrets still env-injected; API egress open for kube-apiserver — see follow-ups on [#42](https://github.com/virtfoundry/helm-charts/issues/42). Coordinates [core UI/API non-root images](https://github.com/virtfoundry/core).
- **Breaking:** `platform.networking.isolated.enabled` defaults to `false`. A default chart install no longer schedules the hostNetwork bridge DaemonSet. Opt in for Multus host bridges; privileges documented in [Host bridges](docs/guide/configuration.md#host-bridges-isolated--public) — closes [#40](https://github.com/virtfoundry/helm-charts/issues/40).
- Bridge DaemonSet: dedicated SA (`automountServiceAccountToken: false`), drop `hostPID`, replace `privileged: true` with `NET_ADMIN` (+ `NET_RAW` for DHCP), pin alpine by digest, empty default tolerations (respect control-plane NoSchedule). Residual: public DHCP still runs `apk add dnsmasq` at runtime until a prebuilt image exists ([#54](https://github.com/virtfoundry/helm-charts/issues/54)).
- **Breaking:** `ingress.enabled` defaults to `false`. Enabling Ingress requires `ingress.tls` (or `ingress.allowCleartext: true` for lab HTTP). Gateway example binds `sectionName: websecure`; HTTP→HTTPS redirect example at [httproute-https-redirect.yaml](docs/examples/httproute-https-redirect.yaml) — closes [#41](https://github.com/virtfoundry/helm-charts/issues/41). See [Ingress and TLS](docs/guide/configuration.md#ingress-and-tls).
- Expose `api.security.allowedOrigins` in chart values → ConfigMap `security.allowed_origins` for CORS / WS Origin allowlist ([core#98](https://github.com/virtfoundry/core/issues/98) / [PR #113](https://github.com/virtfoundry/core/pull/113)) — closes [#51](https://github.com/virtfoundry/helm-charts/issues/51). Same-origin UI proxy needs nothing; split UI/API must set the list.
- Document CDI importer egress NetworkPolicy (tenant NS, not chart release NS) aligned with [core#95](https://github.com/virtfoundry/core/issues/95) allowlist — closes [#49](https://github.com/virtfoundry/helm-charts/issues/49). Policy is created by core on tenant ensure; chart docs cover private-mirror extensions ([example](docs/examples/cdi-importer-egress-private-mirror.yaml)).

**Breaking (security).** The `virtfoundry` chart no longer ships default credentials. `secrets.rootPassword` (min 12 chars) and `secrets.jwtSecret` (min 32 chars) are required, the published sentinels `virtfoundry` / `change-me-in-production` are rejected, and `secrets.existingSecret` is supported for GitOps. An upgrade that omits the values reuses the ones already stored in the live Secret. See [Secrets](docs/guide/configuration.md#secrets) — [#37](https://github.com/virtfoundry/helm-charts/issues/37).

Security: platform hook Jobs no longer share a wildcard ClusterRole. Each Job gets a scoped ServiceAccount that is deleted when the hook phase succeeds. Upgrades must remove the old `virtfoundry-platform` ServiceAccount/ClusterRole/ClusterRoleBinding by hand — see [docs/project/changelog.md](docs/project/changelog.md).

## [0.7.1] - 2026-09-04

Charts `0.7.1`. Default images `0.7.1` (VM create hides platform Windows ISO until the tenant uploads one). Docs: chart default values page. Chart: storage class `auto` (Longhorn if present). Public CIDR can inherit Node InternalIP (`autoFromCluster`). Script `scripts/detect-host-public-net.sh`.

## [0.7.0] - 2026-09-02

First tagged CRD-store / operator chart line (no separate `v0.6.0` / chart `0.6.0` tag was ever published). Charts `0.7.0`. CRD store default; `virtfoundry-operator` chart shipped. MySQL/worker templates and `values-kubernetes.yaml` removed. New [Platform prerequisites](docs/guide/prerequisites.md) guide with KubeVirt, Multus, CDI, Longhorn, MetalLB, CSI snapshotter install links. Docs: install prerequisites, VM snapshot screenshots, simplified quick install.

## [0.5.0] - 2026-08-16

Pre-1.0 line. Premature `v1.x` / `virtfoundry-1.x` tags and the `v1.5.0` GitHub Release were deleted in the 2026-09-27 cleanup (already yanked from the Helm index). Default images `0.5.0`. Pin Helm `--version 0.5.0`. Absorbs features that had been published under the premature 1.x chart line (IAM/VPC/volumes/offerings/templates/dedicated CPU, etc.).

## [0.2.0] - 2026-08-02

Public network profile, bridge CNI NAD, MkDocs site, versioning rules, configurable gateway and IP pool.

## [0.1.0] - 2026-08-01

Initial Helm chart and GitHub Pages Helm repository.
