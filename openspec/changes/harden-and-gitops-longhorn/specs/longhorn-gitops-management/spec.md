# Spec Delta

## Purpose

Brings the cluster's Longhorn storage deployment, settings, and recurring job definitions under declarative FluxCD GitOps management without disrupting existing volumes or weakening existing disk-safety safeguards.

## ADDED Requirements

### Requirement: Longhorn is managed declaratively by FluxCD
The cluster SHALL manage the `longhorn-system/longhorn` Helm release (chart version `1.8.0` from `https://charts.longhorn.io`) and its `RecurringJob` definitions via FluxCD manifests in Git.

#### Scenario: In-place Flux adoption preserves running storage
- **WHEN** FluxCD adopts the existing `longhorn-system/longhorn` Helm v3 release
- **THEN** all existing Longhorn volumes remain attached and healthy with no volume recreation or data loss

#### Scenario: Declarative ingress and data path match live cluster
- **WHEN** FluxCD reconciles the `longhorn` `HelmRelease`
- **THEN** `defaultSettings.defaultDataPath` remains `/mnt/kubernetes-data/longhorn/`, `ingress.host` remains `longhorn.elite.internal` (`ingressClassName: internal`), and `persistence.defaultClass` remains `false`

### Requirement: Flux-managed Longhorn preserves orphan cleanup safeguards
The FluxCD `longhorn` `HelmRelease` SHALL explicitly preserve the existing `longhorn-orphan-cleanup` safety settings (`orphan-auto-deletion: "true"`, `storage-minimal-available-percentage: 25`, and `storage-reserved-percentage-for-default-disk: 30`).

#### Scenario: Reconciliation retains orphan cleanup and disk margins
- **WHEN** FluxCD upgrades or reconciles the `longhorn` `HelmRelease`
- **THEN** `orphan-auto-deletion` remains `"true"`, `storage-minimal-available-percentage` remains `25`, and `storage-reserved-percentage-for-default-disk` remains `30`
