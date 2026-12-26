# Spec Delta

## Purpose

Limits Longhorn per-node replica rebuild concurrency to prevent rebuild storms from saturating 4-core nodes and removes empty errored `InstanceManager` resources left behind while `elite-remote-node1` is offline.

## ADDED Requirements

### Requirement: Per-node replica rebuild concurrency is capped for 4-core nodes
Longhorn SHALL enforce `concurrent-replica-rebuild-per-node-limit` at `2` so a transient node stall dropping multiple replicas cannot launch 5 simultaneous rebuilds on a single 4-core node.

#### Scenario: Multiple replicas drop on one node
- **WHEN** more than 2 Longhorn replicas fail simultaneously due to a node stall
- **THEN** Longhorn rebuilds at most 2 replicas concurrently per node, limiting disk and CPU saturation

### Requirement: Empty errored InstanceManagers for offline elite-remote-node1 are cleaned up
The `kube-system/remote-node-lifecycle` controller SHALL delete `InstanceManager` CRs targeting `elite-remote-node1` when `elite-remote-node1` is not `Ready`, the `InstanceManager` reports `currentState=error`, and it holds zero engines and zero replicas.

#### Scenario: Offline remote node leaves empty errored InstanceManager
- **WHEN** `elite-remote-node1` is `Ready=False` or `Unknown` and its `InstanceManager` is in `error` state with no pod, engines, or replicas
- **THEN** `remote-node-lifecycle` deletes the stale `InstanceManager` CR so `longhorn-manager` stops logging repeated deletion warnings

#### Scenario: Remote node returns online
- **WHEN** `elite-remote-node1` transitions back to `Ready=True`
- **THEN** `remote-node-lifecycle` performs no deletion and Longhorn creates a healthy `InstanceManager` for the node
