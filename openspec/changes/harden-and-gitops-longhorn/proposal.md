# Proposal

## Why

Root-cause investigation of the two real cluster failures on `2026-12-25` exposed systemic Longhorn configuration drift and unnecessary backup load:

- `longhorn-system/weekly-nfs-backup-29963520` hit `BackoffLimitExceeded` (`1` min `backup-execution-timeout`, `concurrency: 1`) while backing up **`~126 GiB` of non-critical/redundant volumes**—including Prometheus (`58.21Gi` actual inside `30Gi`), Loki logs (`42.09Gi` actual inside `25Gi`), CNPG `pg_wal` disks (`26.13Gi` already archived via Barman to MinIO), and even `torrents/transmission-incomplete` (`longhorn-single-nojobs`, still tagged `default`).
- The `2026-12-25 16:10-16:12 PST` stall on `elite4` dropped 11 replicas simultaneously and triggered a rebuild storm under `concurrent-replica-rebuild-per-node-limit: 5` on 4-core nodes, saturating `elite4` (`load1/cores = 6.11`) and `elite2` (`sda` `0.83`, `load1/cores = 3.11`).
- Longhorn (`1.8.0`, rev 5, installed imperatively `2025-04-25`) is **not** Flux-managed, so settings, `RecurringJob`s, and hardening drift silently outside GitOps.
- An orphaned `error`-state `InstanceManager` (`instance-manager-b2d944340b815d83ad1f08281ac9cef5`, `0` engines, `0` replicas) for offline `elite-remote-node1` causes `longhorn-manager` to log a deletion warning every 30 seconds to Loki.

## What Changes

- **Transition Longhorn to FluxCD GitOps** (in-place zero-downtime adoption of existing Helm v3 release `longhorn-system/longhorn` v1.8.0 rev 5):
  - Add `sources/helm/longhorn.yaml` (`https://charts.longhorn.io`) and register it in `sources/helm/kustomization.yaml`.
  - Add `apps/storage/longhorn/ks.yaml` and `apps/storage/longhorn/app/` (`helm-release.yaml`, `recurring-jobs.yaml`, `kustomization.yaml`) matching all live user-supplied values (`defaultDataPath: /mnt/kubernetes-data/longhorn/`, `ingress` on `longhorn.elite.internal`, `persistence.defaultClass: false`, `backupTargetName: default`) and preserving existing `longhorn-orphan-cleanup` guardrails (`orphanAutoDeletion: true`, `storageMinimalAvailablePercentage: 25`, `storageReservedPercentageForDefaultDisk: 30`).
- **Switch Longhorn backups to opt-in (exclude logs, metrics, WALs, incomplete downloads)**:
  - Keep `trim` (`filesystem-trim`, `0 0 * * *`) in `groups: ["default"]` so **all** volumes still get nightly sparse-block reclamation.
  - Move `weekly-nfs-backup` (`0 16 * * 0`) and `monthly-nfs-backup` (`0 17 1 * *`) to `groups: ["backup"]` (opt-in).
  - Label **only** durable stateful volumes with `recurring-job-group.longhorn.io/backup=enabled` (databases/app configs), explicitly excluding `observability/storage-loki-0`, `observability/prometheus-*`, `observability/alertmanager-*`, `nextcloud/*-wal`, and `torrents/transmission-incomplete`.
  - Remove the erroneous `recurring-job-group.longhorn.io/default` label where inappropriate or keep `default` strictly for `trim`.
- **Safe immediate Longhorn hardening** (applied declaratively in HelmRelease values + cleared live):
  - Raise `backup-execution-timeout` from `1` -> `10` minutes.
  - Lower `concurrent-replica-rebuild-per-node-limit` from `5` -> `2`.
  - Delete stale failed Job `longhorn-system/weekly-nfs-backup-29963520` to clear the sole active `KubeJobFailed` alert.
- **Address the other discovered issues**:
  - Extend `apps/kube-system/remote-node-lifecycle.yaml` (with minimal `longhorn.io` `instancemanagers` RBAC) to delete empty `error`-state `InstanceManager` CRs (`0` engines, `0` replicas) for offline `elite-remote-node1`, stopping the 30-second Loki log spam.
  - Document concrete solutions in `design.md` for: (a) reclaiming Prometheus (`58.21Gi`/`30Gi`) and Loki (`42.09Gi`/`25Gi`) snapshot bloat via snapshot cleanup + `trim`, (b) auditing/pruning the 8 detached/stale volumes (`~35Gi`) and 54 orphaned `BackupVolume` CRs (separate confirmation before any deletion!), (c) confirming the benign `elite4` `collectNodeDiskCount` warning, and (d) host-level `elite4` kernel `7.0.0-38-generic` / NVMe journal inspection.

## Capabilities

### New Capabilities

- `longhorn-gitops-management`: Governs FluxCD ownership of the `longhorn` HelmRelease, `HelmRepository`, and `RecurringJob` CRs in `longhorn-system` while preserving existing volume data and `longhorn-orphan-cleanup` safety settings.
- `longhorn-backup-policy`: Governs opt-in Longhorn NFS backup scheduling (`groups: ["backup"]`) excluding logs, metrics, WALs, and ephemeral downloads, while keeping nightly `filesystem-trim` enabled across all volumes and setting resilient backup timeouts.
- `longhorn-resilience`: Governs bounded per-node replica rebuild concurrency and cleanup of empty `error`-state `InstanceManager` resources for offline `elite-remote-node1`.

### Modified Capabilities

<!-- None. Existing longhorn-orphan-cleanup requirements are preserved as-is. -->

## Impact

- **New / modified files**:
  - `sources/helm/longhorn.yaml` and `sources/helm/kustomization.yaml`
  - `apps/storage/longhorn/ks.yaml`, `apps/storage/longhorn/app/helm-release.yaml`, `apps/storage/longhorn/app/recurring-jobs.yaml`, `apps/storage/longhorn/app/kustomization.yaml`, `apps/storage/kustomization.yaml`
  - `apps/kube-system/remote-node-lifecycle.yaml`
- **Cluster operations (during apply, NOT during propose)**:
  - In-place Flux adoption of `longhorn-system/longhorn` (`1.8.0`).
  - Live `settings.longhorn.io` update (`backup-execution-timeout: "10"`, `concurrent-replica-rebuild-per-node-limit: "2"`).
  - Deletion of stale failed Job `longhorn-system/weekly-nfs-backup-29963520`.
  - Labeling approved durable Longhorn volumes with `recurring-job-group.longhorn.io/backup=enabled`.
- **No breaking changes** to PVCs, running workloads, or existing backups. No detached volumes or `BackupVolume` CRs will be deleted without explicit confirmation.
