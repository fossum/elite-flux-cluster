# Proposal

## Why

The cluster's **three largest Longhorn volumes** store **bulk data with 3-way local SSD replication** even though TrueNAS (`truenas-iscsi-api-csi` and `truenas-nfs-api-csi`, both `reclaimPolicy: Retain`, `allowVolumeExpansion: true`) already provides RAIDZ redundancy and ZFS snapshots on the LAN:

- `gitlab/gitlab-cnpg-main-17-1` (`40Gi`, `39.2 GiB` actual × 3 = **`~118 GiB`**) — violates the repo's CNPG tiered-storage standard (`storage` on TrueNAS, `walStorage` on Longhorn).
- `observability/storage-loki-0` (`25Gi`, `19.65 GiB` actual × 3 = **`~59 GiB`**) — 7-day log storage.
- `observability/prometheus-kube-prometheus-stack-db-prometheus-kube-prometheus-stack-0` (`30Gi`, `19.05 GiB` actual × 3 = **`~57 GiB`**) — 7-day TSDB metrics.

While `elite4` is out for SSD replacement, the remaining `256GB` nodes (`elite5` at `77.4%` warning, `elite1` at `54.1%`) are unnecessarily squeezed by **`~234 GiB`** of redundant bulk replicas. Moving bulk redundancy to TrueNAS directly matches the cluster's architecture and frees local NVMe SSD capacity for fast, low-latency workloads (CNPG `walStorage`, app configs).

## What Changes

- **Phase 1 — Observability bulk storage to `truenas-iscsi-api-csi`** (low risk, `7d` retention, block storage):
  - Update `apps/infrastructure/observability/app/loki.helm-release.yaml` (`singleBinary.persistence.storageClass: truenas-iscsi-api-csi`, keeping `size: 25Gi`).
  - Update `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml` (`prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName: truenas-iscsi-api-csi`, keeping `storage: 30Gi`).
  - Perform an `rsync` copy of existing 7d data from the old Longhorn PVCs to the new `truenas-iscsi-api-csi` PVCs during cutover and retire the old Longhorn PVCs once verified healthy.
  - Note: Keep `alertmanager` (`2Gi` / `0.42Gi`) on `longhorn` so alerting remains available even during a TrueNAS maintenance window.
- **Phase 2 — `gitlab/gitlab-cnpg-main-17` to HA CNPG tiered storage** (separate, conservative cutover):
  - Follow the repo's CNPG tiered-storage standard with **`instances: 2`** (HA across nodes): `storage.storageClass: truenas-nfs-api-csi` (`PGDATA`, `50Gi`) and `walStorage.storageClass: longhorn` (`30Gi`).
  - Provision via a **new** side-by-side CNPG `Cluster` bootstrap (import/clone or Barman recovery) with writes quiesced during cutover, keeping the old `40Gi` Longhorn volume untouched until row-count/app verification passes.
- **Intermediate safeguard (optional during apply)**:
  - Lower `numberOfReplicas` from `3` → `2` on `loki-0`/`prometheus` only if `elite5` needs immediate relief before Phase 1 completes.

## Capabilities

### New Capabilities

- `truenas-bulk-storage-tiering`: Establishes TrueNAS CSI (`truenas-iscsi-api-csi` for TSDB/block observability data, `truenas-nfs-api-csi` for CNPG bulk `PGDATA`) as the redundancy layer for bulk persistent volumes, reserving Longhorn local SSDs for latency-sensitive data (`walStorage`, small app configs, and Alertmanager).

### Modified Capabilities

<!-- None. Existing node-disk-alerting, node-hardware-alerting, and longhorn-backup-policy remain unchanged. -->

## Impact

- **Modified manifests**:
  - `apps/infrastructure/observability/app/loki.helm-release.yaml`
  - `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml`
  - `apps/gitlab/cnpg-cluster-17.yaml` (Phase 2 cutover — or new side-by-side cluster manifest during migration)
- **Expected SSD reclamation**: **`~234 GiB`** cluster-wide (`~116 GiB` in Phase 1 + `~118 GiB` in Phase 2), clearing `elite5`'s `NodeFilesystemUsageHigh` warning permanently.
- **Trade-off**: Loki, Prometheus, and GitLab `PGDATA` now share TrueNAS as their storage dependency (already true for `storage/minio`, `nextcloud-cnpg-main`, and `grafana-cnpg-main`). `Alertmanager` intentionally stays on `longhorn` to stay independent of TrueNAS outages.
