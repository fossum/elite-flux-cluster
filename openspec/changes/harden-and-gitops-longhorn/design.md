# Design

## Context

See [proposal.md](proposal.md) for motivation. Current live state (verified `2026-12-25`):

- **Imperative Helm install**: Release `longhorn` in `longhorn-system`, chart `longhorn-1.8.0` (`appVersion: v1.8.0`), revision `5` (`2025-04-25`). No `longhorn` `HelmRepository` or `HelmRelease` exists in Git yet.
- **Backup target**: `BackupTarget/default` (`available=True`, `nfs://truenas.thefoss.org:/mnt/local-raid/backups/longhorn?nfsOptions=soft,timeo=330,retrans=3`). Note that `defaultBackupStore.backupTarget` in Helm values is `null` because v1.8.0 manages the target as a `BackupTarget` CR.
- **RecurringJobs** (all currently in `groups: ["default"]`):
  - `trim` (`0 0 * * *`, `filesystem-trim`, `retain: 0`, `concurrency: 1`)
  - `weekly-nfs-backup` (`0 16 * * 0`, `backup`, `retain: 6`, `concurrency: 1`, `full-backup-interval: "7"`)
  - `monthly-nfs-backup` (`0 17 1 * *`, `backup`, `retain: 6`, `concurrency: 1`, `full-backup-interval: "7"`)
- **All 31 Longhorn volumes** currently carry `recurring-job-group.longhorn.io/default: enabled`—including `torrents/transmission-incomplete` (`longhorn-single-nojobs`, `200G` logical / `4.13G` actual).
- **Existing `longhorn-orphan-cleanup` guardrails**: `orphan-auto-deletion: "true"`, `storage-minimal-available-percentage: "25"`, `storage-reserved-percentage-for-default-disk: "30"`.
- **Other discovered issues**:
  - Prometheus PVC `pvc-b7bd059f` (`30Gi` logical / **`58.21Gi` actual**) has 4 snapshots totaling `56.57Gi` (`monthly--40b0892d` `19.18Gi`, `weekly-n-0f5a4fc5` `24.60Gi`, `weekly-n-5feff7cb` `0.06Gi`, plus `219e49ff` `12.73Gi` `ready=False` created during the `2026-12-26T00:12:14Z` rebuild storm). Loki is `42.09Gi` / `25Gi`; Plex is `9.98Gi` / `5Gi`.
  - `InstanceManager/instance-manager-b2d944340b815d83ad1f08281ac9cef5` (`elite-remote-node1`, `state=error`, `apiVer=0`, `0` engines, `0` replicas, pod `NotFound`) triggers a deletion warning from `longhorn-manager-g9hng` every 30s.
  - `8` detached volumes (`~35Gi` total) and `54` stale/orphaned `BackupVolume` CRs remain from deleted PVCs dating back to Dec 2025.
  - `elite4` logs `"Failed to get filesystem device type of /mnt/kubernetes-data/longhorn/"` (`setting_controller.go:1860`). All nodes store Longhorn under the subpath `/mnt/kubernetes-data/longhorn/` and have empty `diskDriver`; the warning is benign telemetry in v1.8.0.
  - `elite4` is the only node on Ubuntu `26.04.1 LTS` / kernel `7.0.0-38-generic` (others run Ubuntu `24.04` / `6.8.0-155-generic`), and suffered a silent whole-node stall at `2026-12-26T00:10:53Z` with `23.4 GiB` RAM free.

## Goals / Non-Goals

**Goals:**
- Adopt `longhorn-system/longhorn` (`1.8.0`) into FluxCD in-place with zero volume downtime or data loss.
- Make NFS backups strictly opt-in (`groups: ["backup"]`) so ephemeral/log/metrics/WAL/download PVCs never bloat NFS backups again, while keeping nightly `trim` on all volumes.
- Apply the safe immediate hardening (`backup-execution-timeout: 10`, `concurrent-replica-rebuild-per-node-limit: 2`, clear stale Job `weekly-nfs-backup-29963520`).
- Stop the 30-second Loki spam from `elite-remote-node1`'s empty errored `InstanceManager`.
- Provide concrete, safe solutions for snapshot bloat, detached/orphan cleanup, and the `elite4` host stall.

**Non-Goals:**
- Upgrading Longhorn past `1.8.0` (keep version pinned during Flux adoption to isolate drift).
- Deleting any detached volumes or `BackupVolume` CRs automatically without explicit user approval after audit.
- Changing `StorageClass` parameters on existing PVCs (`StorageClass` parameters are immutable in Kubernetes).
- Fixing `elite4` host OS/kernel inside GitOps (requires SSH host log inspection first).

## Decisions

### 1. In-place FluxCD adoption under `apps/storage/longhorn/`

- **Chosen**:
  - `sources/helm/longhorn.yaml` (`HelmRepository` named `longhorn` in `flux-system`, URL `https://charts.longhorn.io`).
  - `apps/storage/longhorn/ks.yaml` + `apps/storage/longhorn/app/{helm-release.yaml,recurring-jobs.yaml,kustomization.yaml}`, registered in `apps/storage/kustomization.yaml`.
  - `HelmRelease` sets `spec.releaseName: longhorn`, `spec.targetNamespace: longhorn-system`, `chart: longhorn`, `version: 1.8.0`, matching live user-supplied values **plus**:
    ```yaml
    defaultSettings:
      defaultDataPath: /mnt/kubernetes-data/longhorn/
      backupExecutionTimeout: 10
      concurrentReplicaRebuildPerNodeLimit: 2
      orphanAutoDeletion: true
      storageMinimalAvailablePercentage: 25
      storageReservedPercentageForDefaultDisk: 30
    ```
  - Leave `defaultBackupStore.backupTarget: null` and `backupTargetCredentialSecret: null` so the existing `BackupTarget/default` CR is preserved untouched.
  - Pre-adoption safety check: run `helm template` / `helm upgrade --dry-run` against the live `longhorn-1.8.0` release before letting Flux reconcile to verify zero unexpected resource replacements (especially CRDs, `StorageClass`, and `BackupTarget`).
- **Alternatives considered**:
  - *Uninstall and reinstall via Flux*: Unacceptable—risks detaching/corrupting all 31 volumes.
  - *Put Longhorn under `apps/infrastructure/`*: `apps/storage/` already hosts `minio`, `truenas-iscsi`, and `truenas-nfs`, keeping all storage providers co-located.

### 2. Opt-in backup policy: `trim` stays `default`, NFS backups move to `backup`

- **Chosen**: Keep `trim` in `groups: ["default"]`, move `weekly-nfs-backup` and `monthly-nfs-backup` to `groups: ["backup"]`. Apply `recurring-job-group.longhorn.io/backup=enabled` **only** to durable stateful volumes:

| Category | Volumes | Backup Policy | Notes |
| :--- | :--- | :--- | :--- |
| **Exclude (logs/metrics/alerts)** | `observability/storage-loki-0` (`42.09G`), `observability/prometheus-*` (`58.21G`), `observability/alertmanager-*` (`0.42G`) | **No backup** (`trim` only) | Ephemeral observability data (`7d` retention) |
| **Exclude (CNPG WAL)** | `nextcloud/nextcloud-cnpg-main-2-wal` (`13.29G`), `nextcloud/nextcloud-cnpg-main-3-wal` (`12.84G`) | **No backup** (`trim` only) | Barman continuously archives WAL to MinIO |
| **Exclude (temp downloads)** | `torrents/transmission-incomplete` (`4.13G`) | **No backup** (`trim` only) | Recreated downloads; already `longhorn-single-nojobs` |
| **Exclude (CNPG DBs w/ Barman)** | `gitlab/gitlab-cnpg-main-17-1` (`38.24G`) | **No backup** (`trim` only) | Already covered by CNPG Barman + GitLab toolbox backups |
| **Backup (durable stateful)** | `finance/momentum-day-trader-cnpg-{1,2}`, `games/valheim-config` (attached), `home/garage-fridge-cnpg-main-1`, `home/mosquitto-{configinc,data}`, `media/jellyfin-{config,data}`, `media/plex-config`, `nextcloud/nextcloud-stage-nextcloud`, `torrents/{lazy-librarian,prowlarr,radarr,sonarr,transmission}-config`, `web-services/vpn-dockovpn-config` (16 attached vols) | **`backup=enabled`** | Durable app configs and smaller DBs |
| **Detached (audit separately)** | `gitlab/gitlab-cnpg-main-1`, `mariadb/data-mariadb-0`, `postgres/data-postgres-postgresql-0`, `torrents/readarr-config`, old `games/valheim-config`, old `nextcloud-cnpg-main-{1,2}-wal` (8 vols, `~35Gi`) | **No backup** pending audit | Confirm unused before deleting |

- **Immediate savings**: Drops weekly backup footprint by **`~169 GiB`** (`58.21 + 42.09 + 0.42 + 13.29 + 12.84 + 4.13 + 38.24 = 169.22 GiB` excluded!) and ensures future log/metrics/cache PVCs never auto-enroll in NFS backups.
- **Alternative considered**: *Keep backups in `default` and opt-out bad PVCs*: Fragile—every newly created ephemeral PVC silently joins NFS backups again.

### 3. Safe solutions for the remaining discovered issues

1. **Snapshot bloat on Prometheus (`58.21G`/`30G`), Loki (`42.09G`/`25G`), Plex (`9.98G`/`5G`)**:
   - Once Prometheus & Loki are excluded from `backup`, their old `weekly-n-*` and `monthly--*` Longhorn snapshots (`~44Gi` on Prometheus alone!) are no longer needed for backup chains. Deleting those user-created snapshots + triggering a snapshot purge and `trim` reclaims the sparse blocks online with zero downtime. (On Plex, keep backup enabled and run snapshot cleanup/purge + `trim` after checking old snapshots.)
2. **Stuck `error` `InstanceManager` on offline `elite-remote-node1`**:
   - Extend `apps/kube-system/remote-node-lifecycle.yaml` with minimal RBAC (`apiGroups: ["longhorn.io"]`, `resources: ["instancemanagers"]`, `verbs: ["get", "list", "delete"]`). When `elite-remote-node1` is not `Ready`, delete any `InstanceManager` labeled `longhorn.io/node=elite-remote-node1` ONLY if `currentState == "error"`, `instanceEngines` is empty, and `instanceReplicas` is empty. Longhorn recreates a fresh `InstanceManager` when the node returns online.
3. **8 detached volumes (`~35Gi`) & 54 stale `BackupVolume` CRs**:
   - Audit only (read-only list with PVC existence check) during apply; delete only after explicit user confirmation.
4. **`elite4` `"Failed to get filesystem device type"` warning**:
   - Confirmed benign Longhorn v1.8.0 `collectNodeDiskCount` telemetry warning caused by using subpath `/mnt/kubernetes-data/longhorn/` (disk `Ready=True`, `Schedulable=True`). No action needed.
5. **`elite4` whole-node stall (`2026-12-26T00:10:53Z`)**:
   - Lowering `concurrent-replica-rebuild-per-node-limit: 2` mitigates the *blast radius* on 4-core nodes. For *root cause*, inspect `elite4` host `journalctl -k --since "2026-12-25 16:05" --until "2026-12-25 16:20"` (NVMe reset, NIC flap, kernel stall) and consider aligning `elite4` back to Ubuntu `24.04` / kernel `6.8.x` if kernel `7.0.0-38-generic` regressions appear.

## Risks / Trade-offs

- **[Risk] Flux adopting `longhorn-1.8.0` could trigger unexpected rolling restarts or overwrite custom fields** → Mitigation: Run `helm upgrade --dry-run` comparing exact rendered manifests against the live release before committing `HelmRelease`.
- **[Risk] Setting `defaultSettings.backupExecutionTimeout` / `concurrentReplicaRebuildPerNodeLimit` in Helm values may not override already-persisted `settings.longhorn.io` CRs on an existing install** → Mitigation: Longhorn treats `defaultSettings` as defaults/initial values on existing releases; update the live `settings.longhorn.io` CRs too during apply and verify both HelmRelease and live CR values match.
- **[Risk] Deleting `InstanceManager` CRs from `remote-node-lifecycle` could disrupt a briefly flapping node** → Mitigation: Guard deletion strictly on `READY != "True"`, `currentState == "error"`, `engines == 0`, AND `replicas == 0`.
- **[Risk] Moving `weekly-nfs-backup` to `groups: ["backup"]` before labeling durable volumes would skip backups on Sunday** → Mitigation: Label all 16 durable volumes with `recurring-job-group.longhorn.io/backup=enabled` **before** switching the `RecurringJob` group from `default` to `backup`.

## Migration Plan

1. Apply immediate safe live hardening first: set `backup-execution-timeout="10"`, `concurrent-replica-rebuild-per-node-limit="2"`, and delete stale Job `longhorn-system/weekly-nfs-backup-29963520` (clears the only firing alert immediately).
2. Add `sources/helm/longhorn.yaml` and `apps/storage/longhorn/` manifests; dry-run validate against live `longhorn-1.8.0` rev 5; commit/push and reconcile Flux.
3. Label the 16 durable volumes `recurring-job-group.longhorn.io/backup=enabled`, confirm labels, then switch `weekly-nfs-backup` and `monthly-nfs-backup` to `groups: ["backup"]`.
4. Extend `apps/kube-system/remote-node-lifecycle.yaml` and verify the empty errored `InstanceManager` for `elite-remote-node1` is removed and Loki warnings stop.
5. Delete obsolete Prometheus/Loki backup snapshots, trigger `trim`, and report reclaimed GB plus an audit list of the 8 detached volumes & 54 orphan `BackupVolume`s for user sign-off.
6. **Rollback**: Revert Git commits and reconcile Flux; restore original `settings.longhorn.io` values (`1` and `5`) and move backup `RecurringJob`s back to `groups: ["default"]`. No volumes or backups are deleted by rollback.

## Open Questions

- Which of the 8 detached volumes (`~35Gi`) and 54 stale `BackupVolume` CRs can be permanently deleted? (Handled via read-only audit + explicit confirmation before any deletion.)
- Confirmed: `gitlab/gitlab-cnpg-main-17-1` (`38.24G`) is excluded from Longhorn NFS backups.
