# Spec Delta

## Purpose

Ensures Longhorn automatically reclaims unreferenced replica directories left behind after node reboots or temporary disconnections while protecting active and detached Longhorn volumes.

## ADDED Requirements

### Requirement: Longhorn automatically deletes orphaned replica data
Longhorn SHALL have `orphan-auto-deletion` enabled (`"true"`) so unreferenced replica directories on `/mnt/kubernetes-data/longhorn/replicas/` are automatically cleaned up after Longhorn registers an `Orphan` resource.

#### Scenario: Node reboot leaves behind a superseded replica directory
- **WHEN** a node disconnects and reconnects after Longhorn has rebuilt a healthy replica elsewhere, creating an `Orphan` resource for the stale directory
- **THEN** Longhorn automatically deletes the orphaned directory on disk and removes the `Orphan` resource without affecting active or detached volumes

### Requirement: Disk scheduling safety margins remain enforced
Longhorn SHALL maintain `storage-minimal-available-percentage` at `25` and `storage-reserved-percentage-for-default-disk` at `30` to prevent scheduling new replicas onto nearly full disks.

#### Scenario: Disk approaches minimal available threshold
- **WHEN** a node's `/mnt/kubernetes-data` disk drops below `25%` available space
- **THEN** Longhorn marks the disk unschedulable for new replicas
