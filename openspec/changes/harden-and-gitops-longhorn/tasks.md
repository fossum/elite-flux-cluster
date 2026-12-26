# Tasks

## 1. Safe Immediate Longhorn Hardening

- [x] 1.1 Patch live Longhorn `settings.longhorn.io` in `longhorn-system`: set `backup-execution-timeout` to `"10"` and `concurrent-replica-rebuild-per-node-limit` to `"2"`. Verify via `kubectl get settings.longhorn.io -n longhorn-system backup-execution-timeout concurrent-replica-rebuild-per-node-limit`.
- [x] 1.2 Delete stale failed Job `longhorn-system/weekly-nfs-backup-29963520` and verify via `.agents/skills/prometheus/scripts/prom_tool.py alerts` that `KubeJobFailed` clears and only `Watchdog` remains firing.

## 2. Transition Longhorn to FluxCD GitOps

- [x] 2.1 Add `sources/helm/longhorn.yaml` (`HelmRepository` named `longhorn` pointing to `https://charts.longhorn.io`) and register it in `sources/helm/kustomization.yaml`. Verify YAML syntax and `kustomize build sources/helm`.
- [ ] 2.2 Create `apps/storage/longhorn/ks.yaml` and `apps/storage/longhorn/app/{helm-release.yaml,kustomization.yaml}` pinned to chart `longhorn` version `1.8.0` (`releaseName: longhorn`, `targetNamespace: longhorn-system`), matching live user-supplied values plus hardened `defaultSettings` and preserved `longhorn-orphan-cleanup` guardrails (`orphanAutoDeletion: true`, `storageMinimalAvailablePercentage: 25`, `storageReservedPercentageForDefaultDisk: 30`), and register `longhorn/ks.yaml` in `apps/storage/kustomization.yaml`. Verify YAML syntax, `kustomize build apps/storage/longhorn/app`, and a dry-run `helm upgrade --dry-run` against live revision `5` showing no destructive changes to volumes or `BackupTarget/default`.
- [ ] 2.3 Commit, push, and reconcile Flux (`flux reconcile source git cluster`, `flux reconcile kustomization storage`/longhorn, and `helmrelease/longhorn`). Verify `helmrelease/longhorn` is `Ready=True`, all 31 volumes remain in their prior state (all attached volumes `robustness=healthy`), and `longhorn.elite.internal` ingress + `BackupTarget/default` remain intact.

## 3. Opt-In Backup Policy & Snapshot Hygiene

- [x] 3.1 Label the 16 durable attached volumes listed in `design.md` with `recurring-job-group.longhorn.io/backup=enabled` (excluding `gitlab/gitlab-cnpg-main-17-1`) and verify labels on all 31 volumes so logs, metrics, alerts, CNPG WALs, `gitlab/gitlab-cnpg-main-17-1`, `torrents/transmission-incomplete`, and detached volumes do **not** carry the `backup` label.
- [ ] 3.2 Add `apps/storage/longhorn/app/recurring-jobs.yaml` (and include it in `apps/storage/longhorn/app/kustomization.yaml`) declaring `trim` in `groups: ["default"]` and moving `weekly-nfs-backup` and `monthly-nfs-backup` to `groups: ["backup"]`. Verify via `kubectl get recurringjobs.longhorn.io -n longhorn-system` after Flux reconcile that `trim` targets `default` and both backup jobs target `backup`.
- [ ] 3.3 Remove obsolete user-created backup snapshots (`weekly-n-*`, `monthly--*`) from the excluded `observability/prometheus-*` (`58.21Gi`/`30Gi`) and `observability/storage-loki-0` (`42.09Gi`/`25Gi`) volumes, trigger snapshot purge + `trim`, and verify reduced `actualSize` on both volumes.

## 4. Offline Remote Node InstanceManager Cleanup & Audit

- [ ] 4.1 Update `apps/kube-system/remote-node-lifecycle.yaml` to grant `get`/`list`/`delete` on `longhorn.io/instancemanagers` and delete `InstanceManager` CRs targeting `elite-remote-node1` only when the node is not `Ready`, `currentState == "error"`, `instanceEngines` is empty, and `instanceReplicas` is empty. Verify `kustomize build apps/kube-system` and confirm after reconcile that `instance-manager-b2d944340b815d83ad1f08281ac9cef5` is gone and `longhorn-manager-g9hng` stops logging 30-second deletion warnings in Loki.
- [ ] 4.2 Produce a read-only audit report of the 8 detached volumes (`~35Gi`) and 54 stale `BackupVolume` CRs (confirming which PVCs still exist) without deleting any data, ready for explicit user sign-off.

## Workflow follow-up

- Run `openspec archive harden-and-gitops-longhorn` after all tasks and the next Sunday `weekly-nfs-backup` run succeed cleanly.
- Inspect `elite4` host `journalctl -k --since "2026-12-25 16:05" --until "2026-12-25 16:20"` via SSH to identify the kernel `7.0.0-38-generic` / NVMe stall trigger.
- Approve any deletions from the detached-volume / orphan-`BackupVolume` audit.
- Remember to finish task `3.1` of `tune-alert-rules-and-workload-hygiene` once its 6-hour burst window has elapsed.
