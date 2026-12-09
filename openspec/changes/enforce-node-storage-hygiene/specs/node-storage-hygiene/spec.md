# Spec Delta

## Purpose

Defines observable host-level and cluster-level storage hygiene behaviors that keep node root filesystems, container logs, kernel logs, and terminated pod objects bounded across all always-on cluster nodes.

## ADDED Requirements

### Requirement: Host journald disk usage is bounded
Every always-on cluster node (`elite1`–`elite5`) SHALL enforce a persistent `systemd-journald` maximum disk usage limit of `500M` so system logs cannot grow unbounded on the root filesystem.

#### Scenario: Journald enforces size cap across log growth
- **WHEN** `systemd-journald` writes log entries over time on any node in `elite1`–`elite5`
- **THEN** archived and active journal files remain at or below `500M` on disk

### Requirement: NVMe PCIe AER log spam on elite5 is suppressed
`elite5` SHALL boot with PCIe Active State Power Management disabled (`pcie_aspm=off`) or NVMe power-state latency disabled so the SanDisk/WD SN750 NVMe controller does not flood `dmesg`, `syslog`, and `kern.log` with correctable `RxErr` messages.

#### Scenario: Kernel logs stay free of continuous PCIe RxErr floods
- **WHEN** `elite5` runs under normal cluster load after rebooting with the updated kernel boot parameter
- **THEN** `dmesg` and `kern.log` do not accumulate repeated `PCIe Bus Error: severity=Correctable ... RxErr` entries every few seconds

### Requirement: Kubelet image GC, container logs, and eviction thresholds are enforced
Each node in `elite1`–`elite5` SHALL configure Kubelet to trigger image garbage collection at `75%` disk usage (down to `65%`), rotate container logs at `50Mi` (max `3` files), and enforce soft/hard `nodefs` eviction thresholds (`15%` soft with `2m` grace period, `10%` hard).

#### Scenario: Unused container images are reclaimed before DiskPressure
- **WHEN** a node's root filesystem reaches `75%` utilization
- **THEN** Kubelet garbage-collects unused container images down toward `65%` utilization before reaching the `nodefs.available` eviction threshold

### Requirement: Terminated pods are pruned automatically
The cluster SHALL limit retained terminated (`Failed`/`Succeeded`) pod objects via `terminated-pod-gc-threshold=200` and a daily cleanup job that deletes terminated pods older than `7` days.

#### Scenario: Stale Evicted and Completed pods do not accumulate indefinitely
- **WHEN** pods enter `Failed` (including `Evicted`) or `Succeeded` state and remain terminated for more than `7` days
- **THEN** the scheduled cleanup job deletes those pod objects from the cluster
