# Spec Delta

## Purpose

Provides proactive Prometheus alerting for node root (`/`) and data (`/mnt/kubernetes-data`) filesystem saturation as well as active `DiskPressure` node conditions.

## ADDED Requirements

### Requirement: Node filesystem saturation alerts fire before eviction
Prometheus SHALL evaluate node filesystem utilization on `/` and `/mnt/kubernetes-data` across all scraped nodes and fire a `warning` alert above `75%` utilization for `15m` and a `critical` alert above `85%` utilization for `5m`.

#### Scenario: Node root filesystem exceeds 75% utilization
- **WHEN** `(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes)` for `/` or `/mnt/kubernetes-data` remains above `0.75` for `15m`
- **THEN** Alertmanager receives a `warning` alert identifying the affected node and mountpoint

#### Scenario: Node root filesystem exceeds 85% utilization
- **WHEN** `(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes)` for `/` or `/mnt/kubernetes-data` remains above `0.85` for `5m`
- **THEN** Alertmanager receives a `critical` alert identifying the affected node and mountpoint

### Requirement: Active DiskPressure condition triggers a critical alert
Prometheus SHALL fire a `critical` alert when any cluster node reports `DiskPressure=True` for `2m`.

#### Scenario: Node enters DiskPressure
- **WHEN** `kube_node_status_condition{condition="DiskPressure",status="true"}` equals `1` for `2m`
- **THEN** Alertmanager receives a `critical` alert identifying the affected node
