# Proposal

## Why

The `enforce-workload-ram-reduction` change established the `workload-ram-hygiene` standard and proved it on `media/plex`: after moving `tmp`, `varlogs`, and `varrun` off RAM-backed `tmpfs`, Plex's `shmem` dropped to `4 KiB` (even after `166M` of crashed `EasyAudioEncoder` files wrote to `/tmp` on disk) and `elite5` gained `+2.20 GiB` of `MemAvailable`.

A live cluster audit still shows **24 remaining workloads** (23 Deployments and 1 StatefulSet, `infrastructure/redis`) inheriting TrueCharts `common`-library `emptyDir.medium: Memory` defaults on `tmp`, `varlogs`, and/or `varrun`. Retrofitting these workloads eliminates latent cross-restart `tmpfs` leak risk across the cluster and brings live deployments and the shared `generic-npm` chart into compliance with `workload-ram-hygiene`.

## What Changes

- Extend the `workload-ram-hygiene` specification with requirements covering **existing TrueCharts workloads** and **shared local TrueCharts-based Helm charts** (`charts/generic-npm`), ensuring RAM reduction is enforced across the cluster rather than only on future edits.
- Override `persistence.tmp`, `persistence.varlogs`, and `persistence.varrun` to `type: emptyDir` with `medium: ""` and static `mountPath`s in `charts/generic-npm/values.yaml` (covering `finance/drizzle-studio` and `finance/momentum-day-trader` automatically).
- Override `persistence.tmp`, `persistence.varlogs`, and `persistence.varrun` to `type: emptyDir` with `medium: ""` and static `mountPath`s across the remaining live TrueCharts `HelmRelease` manifests (preserving justified exceptions: `devshm` on all apps, `config` on `infrastructure/cloudflare-ddns`, and existing `gitlab/*`, `gitlab-runner/*`, `observability/*` secret/cert mounts).
- Validate each batch with `helm template` and `kubectl kustomize apps`, roll out via Flux, and confirm with the read-only `kubectl` audit command that zero unintended `tmp`/`varlogs`/`varrun` `Memory` mounts remain.
- **Note on WIP files**: Leave `apps/games/valheim/app/helm-release.yaml` untouched if it holds unrelated uncommitted edits until those are reviewed/cleared (or coordinate cleanly).

## Capabilities

### New Capabilities
<!-- None. Extends the existing workload-ram-hygiene capability. -->

### Modified Capabilities
- `workload-ram-hygiene`: Expand scope from new/modified workloads to cover shared local TrueCharts-based Helm charts and existing live TrueCharts workloads, ensuring zero unintended `tmp`/`varlogs`/`varrun` `emptyDir.medium: Memory` mounts cluster-wide.

## Impact

- **Local charts**: `charts/generic-npm/values.yaml` (affects `finance/drizzle-studio` and `finance/momentum-day-trader`).
- **TrueCharts HelmReleases** (21 remaining manifests across `default`, `games`, `home`, `infrastructure`, `media`, `mirrors`, `storage`, `torrents`, and `web-services`).
- **Rollout behavior**: Updating pod volume specs triggers a rolling/recreate restart per workload (brief interruption for `Recreate` apps and game servers — coordinate `games/*` and `infrastructure/redis` carefully).
- **No data loss**: PVCs and persistent mounts are untouched; only ephemeral `tmp`, `varlogs`, and `varrun` mounts switch from `tmpfs` to local node disk `emptyDir`.
