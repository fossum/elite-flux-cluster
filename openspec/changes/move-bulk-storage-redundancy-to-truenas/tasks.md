# Tasks

## 1. Phase 1 — Move Loki and Prometheus to TrueNAS iSCSI

- [x] 1.1 Update `apps/infrastructure/observability/app/loki.helm-release.yaml` (`singleBinary.persistence.storageClass: truenas-iscsi-api-csi`) and `apps/infrastructure/observability/app/kube-prometheus-stack.helm-release.yaml` (`prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName: truenas-iscsi-api-csi`), keeping `alertmanager` on `longhorn`. Verify YAML syntax and `kubectl kustomize apps/infrastructure/observability/app`.
- [ ] 1.2 Commit, push, and perform controlled StatefulSet PVC cutover for `loki-0` (`storage-loki-0`) and `prometheus-kube-prometheus-stack-0`: scale to `0`, provision the new `truenas-iscsi-api-csi` PVCs, `rsync` existing 7d data from the old Longhorn PVCs onto the new PVCs via a one-shot helper pod (preserving ownership/permissions), delete the old StatefulSets (`--cascade=orphan` as needed), reconcile `observability` via Flux, and verify both PVCs are `Bound` to `truenas-iscsi-api-csi`, pods are `Running`/`Ready`, historical 7d data is readable, Prometheus scrapes all targets, and Loki ingests logs.
- [ ] 1.3 Delete the superseded Longhorn PVCs for `storage-loki-0` and `prometheus-kube-prometheus-stack-0` once verified healthy, confirm `~116 GiB` reclaimed cluster-wide, and verify `elite5` `/mnt/kubernetes-data` drops well below `75%` (`NodeFilesystemUsageHigh` clears).

## 2. Phase 2 — Migrate GitLab PG17 to CNPG Tiered Storage

- [ ] 2.1 Author side-by-side `Cluster` manifest (`gitlab-cnpg-main-17-tiered`) with `instances: 2` (HA across nodes), `storage: 50Gi` on `truenas-nfs-api-csi`, `walStorage: 30Gi` on `longhorn`, `resizeInUseVolumes: true` on both tiers, Barman S3 archiving, and `ScheduledBackup`. Validate with `kubectl apply --dry-run=server`.
- [ ] 2.2 Quiesce GitLab write paths (`webservice`, `sidekiq`, `kas` scaled to `0`), verify zero active DB connections on `gitlabhq_production`, apply `gitlab-cnpg-main-17-tiered` so CNPG imports logically from `gitlab-cnpg-main-17`, and verify matching table counts and spot row counts.
- [ ] 2.3 Cut GitLab over to `gitlab-cnpg-main-17-tiered-rw` / secret, explicitly scale GitLab write deployments back up, verify GitLab health + `ContinuousArchiving=True`, and patch newly provisioned PVs to `persistentVolumeReclaimPolicy: Retain`.
- [ ] 2.4 After burn-in and user confirmation, retire the superseded `40Gi` Longhorn `gitlab-cnpg-main-17-1` volume (`~118 GiB` reclaimed cluster-wide) and verify final disk utilization across `elite1`–`elite5`.

## Workflow follow-up

- Archive `move-bulk-storage-redundancy-to-truenas` once Phase 1 and Phase 2 cutovers and burn-in are verified (`openspec archive move-bulk-storage-redundancy-to-truenas`).
