# stale-pod-reaper Specification

## Purpose

Provides automated, GitOps-managed garbage collection of terminated, evicted, and unknown-status pods across all cluster namespaces once they exceed a configurable retention window.

## Requirements

### Requirement: Reaper periodically deletes stale failed and unknown-status pods
A cluster-wide `CronJob` SHALL periodically inspect pods across all namespaces and delete pods in `Failed` phase (including `Evicted`, `Error`, and `ContainerStatusUnknown` reasons) whose age exceeds the configured retention window.

#### Scenario: Stale evicted or unknown-status pod exceeds retention
- **WHEN** the `CronJob` runs and finds a `Failed` or `ContainerStatusUnknown` pod older than the retention window (e.g., 24 hours)
- **THEN** the reaper deletes that pod object

#### Scenario: Recent failed pod is within retention
- **WHEN** the `CronJob` runs and finds a `Failed` pod newer than the retention window
- **THEN** the reaper preserves the pod so recent failure logs remain inspectable

### Requirement: Reaper cleans up old completed pods without affecting active workloads
The `CronJob` SHALL delete `Succeeded` (`Completed`) pods older than the retention window and MUST NOT delete `Running`, `Pending`, or `Terminating` pods.

#### Scenario: Active or pending pod is untouched
- **WHEN** the `CronJob` runs against namespaces with `Running` or `Pending` pods
- **THEN** no `Running` or `Pending` pod is deleted

#### Scenario: Least-privilege RBAC for pod reaper
- **WHEN** the `CronJob` executes under its dedicated `ServiceAccount`
- **THEN** its `ClusterRole` grants only `get`, `list`, and `delete` permissions on `pods`
