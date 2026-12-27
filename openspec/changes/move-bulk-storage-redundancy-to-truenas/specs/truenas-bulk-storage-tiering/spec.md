# Spec Delta

## Purpose

Moves bulk persistent storage redundancy from 3-way local Longhorn SSD replication onto TrueNAS CSI (`truenas-iscsi-api-csi` for TSDB/block observability data and `truenas-nfs-api-csi` for CNPG `PGDATA`), keeping Longhorn local SSDs reserved for latency-sensitive data and Alertmanager independence.

## ADDED Requirements

### Requirement: Observability TSDB and log volumes use TrueNAS iSCSI block storage
Prometheus (`observability/prometheus-kube-prometheus-stack-0`) and Loki (`observability/loki-0`) SHALL provision their persistent volumes from `truenas-iscsi-api-csi` (with `reclaimPolicy: Retain`) rather than 3-way replicated `longhorn` SSDs.

#### Scenario: Loki and Prometheus run on TrueNAS iSCSI
- **WHEN** the updated `loki` and `kube-prometheus-stack` `HelmRelease`s are applied and their StatefulSet PVCs are provisioned
- **THEN** both PVCs bind to `truenas-iscsi-api-csi`, pods reach `Running`/`Ready`, and Prometheus continues scraping targets while Loki ingests pod logs

#### Scenario: Alertmanager stays independent of TrueNAS
- **WHEN** Prometheus and Loki migrate to `truenas-iscsi-api-csi`
- **THEN** `alertmanager-kube-prometheus-stack-0` remains on `longhorn` so alerting survives TrueNAS maintenance windows

### Requirement: GitLab CNPG uses tiered TrueNAS bulk storage and Longhorn WAL storage
The GitLab PostgreSQL 17 cluster SHALL follow the repository's tiered-storage architecture with `PGDATA` (`storage`) on `truenas-nfs-api-csi` and `walStorage` (`>= 30Gi`) on `longhorn` with `resizeInUseVolumes: true` on both tiers.

#### Scenario: Zero-data-loss side-by-side migration
- **WHEN** the tiered GitLab PostgreSQL 17 cluster is bootstrapped during a quiesced cutover window
- **THEN** table counts and spot row counts match `gitlab-cnpg-main-17`, GitLab reconnects cleanly, continuous Barman WAL archiving reports `ContinuousArchiving=True`, and the old `40Gi` Longhorn volume is retained until sign-off

### Requirement: Local SSD headroom recovers below warning thresholds
After bulk Longhorn volumes are retired following successful cutover, `/mnt/kubernetes-data` utilization across all active worker nodes SHALL remain well below the `75%` warning threshold.

#### Scenario: Retiring bulk Longhorn replicas clears elite5 disk pressure
- **WHEN** the superseded `longhorn` PVCs for Loki, Prometheus, and GitLab `PGDATA` are removed after verified cutover
- **THEN** `elite5` `/mnt/kubernetes-data` drops below `75%` utilization and `NodeFilesystemUsageHigh` resolves
