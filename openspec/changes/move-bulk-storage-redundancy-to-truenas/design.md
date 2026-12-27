# Design

## Context

See [proposal.md](proposal.md) for motivation. Live cluster storage facts verified `2026-12-26`:
- `truenas-iscsi-api-csi` (`org.democratic-csi.api.iscsi`, `Retain`, `allowVolumeExpansion: true`) — ideal for single-writer TSDB/block stores (Prometheus, Loki).
- `truenas-nfs-api-csi` (`org.democratic-csi.api.nfs`, `Retain`, `allowVolumeExpansion: true`) — established cluster standard for CNPG bulk `PGDATA`.
- Largest Longhorn 3-replica volumes today:
  - `gitlab/gitlab-cnpg-main-17-1`: `40Gi` (`39.2 GiB` actual × 3 = `~118 GiB`). Note `apps/gitlab/cnpg-cluster-17.yaml` has NO `walStorage` split and still carries its original PG16->PG17 `bootstrap.initdb.import` block.
  - `observability/storage-loki-0`: `25Gi` (`19.65 GiB` actual × 3 = `~59 GiB`), `168h` (`7d`) retention.
  - `observability/prometheus-kube-prometheus-stack-db-prometheus-kube-prometheus-stack-0`: `30Gi` (`19.05 GiB` actual × 3 = `~57 GiB`), `7d` retention (`15GiB` `retentionSize`).
- `elite5` `/mnt/kubernetes-data` is at `77.43%` (`NodeFilesystemUsageHigh [WARNING]`) on its `131.8 GiB` SSD.

## Goals / Non-Goals

**Goals:**
- Reclaim **`~234 GiB`** of 3-way replicated local SSD space by shifting bulk redundancy to TrueNAS ZFS RAIDZ (`Retain` + ZFS snapshots).
- Keep TSDB/block engines (`prometheus`, `loki`) on **iSCSI block storage** (never NFS) to avoid POSIX/mmap locking hazards.
- Bring `gitlab` PG17 into compliance with the repository's CNPG tiered-storage architecture (`storage` on `truenas-nfs-api-csi`, `walStorage: 30Gi` on `longhorn`).
- Keep `alertmanager` on `longhorn` so alerting remains independent of TrueNAS.

**Non-Goals:**
- Running Longhorn replicas *on top of* TrueNAS NFS/iSCSI (anti-pattern; rejected).
- Migrating `nextcloud-cnpg-main` WALs off Longhorn (already follows the tiered standard — WALs stay on `longhorn` for sub-millisecond `fsync`).
- Migrating small stateful app configs (`plex`, `radarr`, `sonarr`, `prowlarr`, `mosquitto`, `valheim`, etc.) off Longhorn.
- Performing the TrueNAS Garage S3 migration (separate change/task).

## Decisions

### 1. Phase 1: Move Loki (`25Gi`) and Prometheus (`30Gi`) to `truenas-iscsi-api-csi`

- **Chosen**:
  - `apps/infrastructure/observability/app/loki.helm-release.yaml`: `singleBinary.persistence.storageClass: truenas-iscsi-api-csi`.
  - `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml`: `prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName: truenas-iscsi-api-csi`.
  - **Immutable PVC note**: StatefulSet `volumeClaimTemplates` cannot be updated in place. Cutover deletes the StatefulSet with `--cascade=orphan` (or scales to 0), deletes the old Longhorn PVC (or preserves it if copying data first), and lets Flux recreate the StatefulSet with the new `truenas-iscsi-api-csi` PVC.
  - **Data preservation (`rsync`)**: Copy existing 7d data from the old Longhorn PVCs to the newly provisioned `truenas-iscsi-api-csi` PVCs using a one-shot `rsync` pod while the StatefulSet is scaled to `0`, preserving full metrics and log history across the cutover.
- **Alternatives considered**:
  - *`truenas-nfs-api-csi` for Prometheus/Loki*: Rejected — Prometheus TSDB explicitly warns against NFS due to mmap/locking corruption risks.
  - *Lowering Longhorn `numberOfReplicas` to `2` permanently*: Saves only 1/3 (`~38 GiB`) instead of 100% (`~116 GiB`) and keeps bulk telemetry wearing out small `256GB` NVMe SSDs.

### 2. Phase 2: Migrate `gitlab-cnpg-main-17` to tiered storage (`truenas-nfs-api-csi` + `longhorn` `30Gi` WAL)

- **Chosen**: Side-by-side new CNPG `Cluster` (following `cnpg-gitops-recovery` Section 4) — e.g., `gitlab-cnpg-main-17-tiered` with **`instances: 2`** (HA across nodes), `storage: 50Gi` on `truenas-nfs-api-csi`, `walStorage: 30Gi` on `longhorn`, `resizeInUseVolumes: true` on both tiers, and aligned WAL parameters (`archive_timeout: 15min`, `wal_keep_size: 2048MB`, `max_wal_size: 10GB`, `min_wal_size: 2GB`).
- **Cutover sequence**:
  1. Quiesce GitLab write paths (`webservice`, `sidekiq`, `kas` scaled to `0`) and confirm zero active DB connections.
  2. Apply new `Cluster` manifest so CNPG runs `pg_dump`/`pg_restore` logically from live `gitlab-cnpg-main-17`.
  3. Verify table counts and spot row counts match exactly.
  4. Repoint GitLab DB host/secret to `gitlab-cnpg-main-17-tiered-rw`, scale GitLab back up explicitly (Helm won't override manual `0` scale-down), verify `ContinuousArchiving=True`, and keep the old `gitlab-cnpg-main-17` `40Gi` Longhorn volume untouched until explicit sign-off.
- **Alternative considered**: *Changing `storageClass` on `gitlab-cnpg-main-17` in place*: Impossible in Kubernetes/CNPG — PVC `storageClassName` is immutable and CNPG cannot split `walStorage` on an already-initialized cluster.

## Risks / Trade-offs

- **[Risk] TrueNAS outage affects Prometheus, Loki, and GitLab DB simultaneously** → Mitigation: `alertmanager` stays on `longhorn`; TrueNAS already hosts RAIDZ + `storage/minio` + `nextcloud`/`grafana` CNPG bulk data.
- **[Risk] Brief telemetry scrape gap during Phase 1 `rsync` copy** → Mitigation: Acceptable short maintenance window; full existing `7d` history is preserved intact on the new TrueNAS iSCSI volumes.
- **[Risk] GitLab write downtime during Phase 2 cutover** → Mitigation: Quiesced logical import of a ~40Gi DB takes only minutes; old cluster stays intact for instant rollback until verification succeeds.
- **[Risk] `helm upgrade` won't scale GitLab Deployments back up after manual `scale 0`** → Mitigation: Explicit `kubectl scale` step documented in `tasks.md` (matching `cnpg-gitops-recovery` Section 4).

## Migration Plan

1. Execute **Phase 1** (Loki + Prometheus -> `truenas-iscsi-api-csi`), verify healthy scraping/ingestion, retire old Longhorn PVCs (`~116 GiB` reclaimed immediately — drops `elite5` well under `75%`).
2. Execute **Phase 2** (`gitlab-cnpg-main-17` -> side-by-side tiered cluster with `truenas-nfs-api-csi` + `longhorn` `30Gi` WAL) during a brief GitLab maintenance window.
3. Verify `elite1`–`elite5` `/mnt/kubernetes-data` utilization and active alerts (`Watchdog` + `elite4` SMART alerts only).
4. **Rollback**:
   - Phase 1: revert Git commits and re-bind/recreate old Longhorn PVCs.
   - Phase 2: repoint GitLab back to untouched `gitlab-cnpg-main-17-rw` and scale back up.

## Open Questions

- Confirmed: Phase 1 will `rsync` existing `7d` Loki/Prometheus data to `truenas-iscsi-api-csi`, and Phase 2 will deploy `gitlab-cnpg-main-17-tiered` with `instances: 2` for HA.
