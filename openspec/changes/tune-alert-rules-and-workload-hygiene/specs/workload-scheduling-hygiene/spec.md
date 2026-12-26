# Spec Delta

## Purpose

Ensures stateless and ephemeral workloads in the `torrents` namespace are not unintentionally co-located onto a single cluster node by generic volume affinity labels and are provisioned with CPU resources sufficient to avoid recurring throttling alerts during normal bursts.

## ADDED Requirements

### Requirement: Stateless flaresolverr avoids generic config co-location affinity
The `torrents/flaresolverr` deployment SHALL NOT carry a required `podAffinity` rule matching `truecharts.org/pvc=config` and SHALL mount its ephemeral configuration storage at `/config` using an `emptyDir` volume with a static `mountPath`.

#### Scenario: Scheduler places flaresolverr without PVC co-location constraint
- **WHEN** the `torrents/flaresolverr` deployment template is rendered and applied
- **THEN** the pod spec contains no `requiredDuringSchedulingIgnoredDuringExecution` rule matching `truecharts.org/pvc=config` and retains an `emptyDir` mount at `/config`

#### Scenario: VPN sidecar probes remain intact after rollout
- **WHEN** `torrents/flaresolverr` rolls out after removing the co-location affinity
- **THEN** the `flaresolverr-gluetun` container preserves its existing readiness and liveness probes and the pod reaches `2/2 Ready`

### Requirement: flaresolverr CPU allocation prevents periodic throttling bursts
The `torrents/flaresolverr` `main` container SHALL define explicit CPU requests and limits sized above its recurring burst demand so routine challenge-solving bursts do not trigger `CPUThrottlingHigh` pending spikes.

#### Scenario: Routine 6-hour burst window completes without throttling alert
- **WHEN** `torrents/flaresolverr` executes its periodic challenge-solving bursts over a 24-hour observation window
- **THEN** Prometheus records zero `CPUThrottlingHigh` pending or firing events for `flaresolverr`
