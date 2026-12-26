# Spec Delta

## Purpose

Defines Prometheus alerting behavior for FluxCD resource readiness so transient `Ready="Unknown"` reconciliation transitions do not create pending-alert churn while failed or persistently stalled resources still trigger warnings.

## ADDED Requirements

### Requirement: FluxResourceNotReady alerts only on explicit failure
Prometheus SHALL fire the `FluxResourceNotReady` warning alert only when a non-suspended FluxCD resource (`Kustomization`, `HelmRelease`, `GitRepository`, `Bucket`, `HelmRepository`, `HelmChart`, or `OCIRepository`, excluding `type="oci"`) reports `ready="False"` continuously for at least `10m`.

#### Scenario: Transient reconciliation refresh reports Unknown
- **WHEN** a FluxCD `Kustomization` or `HelmRelease` briefly transitions to `ready="Unknown"` during a normal reconciliation cycle and returns to `ready="True"`
- **THEN** `FluxResourceNotReady` does NOT enter `pending` or `firing` state

#### Scenario: Flux resource fails reconciliation for 10 minutes
- **WHEN** a non-suspended FluxCD resource reports `ready="False"` continuously for `10m`
- **THEN** Prometheus fires `FluxResourceNotReady` with `severity="warning"` identifying the resource kind, namespace, and name

### Requirement: Persistently stuck Unknown Flux resources still alert
Prometheus SHALL fire a `FluxResourceStuckUnknown` warning alert when a non-suspended FluxCD resource remains in `ready="Unknown"` persistently over a rolling evaluation window, without entering `pending` on isolated single-scrape transitions.

#### Scenario: Isolated Unknown scrape during normal reconciliation
- **WHEN** a FluxCD resource emits only one or two `ready="Unknown"` samples within the rolling window before returning to `ready="True"`
- **THEN** `FluxResourceStuckUnknown` does NOT enter `pending` or `firing` state

#### Scenario: Reconciliation stalls indefinitely in Unknown
- **WHEN** a non-suspended FluxCD resource emits `ready="Unknown"` across the majority of scrapes over a `15m` window
- **THEN** Prometheus fires `FluxResourceStuckUnknown` with `severity="warning"` identifying the stuck resource kind, namespace, and name
