# workload-ram-hygiene Specification

## Purpose

Establishes repository-wide workload RAM-hygiene requirements so new and modified Kubernetes workloads on this memory-constrained cluster keep temporary, scratch, transcode, log, and runtime data out of RAM-backed `tmpfs` (`emptyDir.medium: Memory`) by default.

## Requirements

### Requirement: Ephemeral workload volumes default to disk or PVC storage
New and modified workloads in this repository SHALL use disk-backed `emptyDir` (no `medium: Memory`) or PersistentVolumeClaims (PVCs) for temporary, scratch, cache, transcode, log, and runtime directories rather than RAM-backed `tmpfs`.

#### Scenario: New or updated workload declares a temporary or scratch mount
- **WHEN** a developer or AI agent adds or modifies a workload manifest or Helm chart that mounts a temporary, scratch, cache, transcode, or log directory
- **THEN** the rendered Pod spec defines the volume as a disk-backed `emptyDir: {}` or a `persistentVolumeClaim` rather than `emptyDir.medium: Memory`

#### Scenario: Large or streaming transcode scratch directories
- **WHEN** a workload performs media transcoding, audio/video analysis, or large temporary file processing
- **THEN** its scratch/transcode directory is backed by a PVC (such as `truenas-nfs-api-csi`) or disk-backed `emptyDir` rather than RAM-backed `tmpfs`

### Requirement: TrueCharts default memory mounts are explicitly overridden
Every new or modified TrueCharts `common`-library `HelmRelease` SHALL explicitly override `persistence.tmp`, `persistence.varlogs`, and `persistence.varrun` to `type: emptyDir` with `medium: ""` and static `mountPath` values so the chart's default `medium: Memory` mounts are disabled.

#### Scenario: Rendering a new or modified TrueCharts HelmRelease
- **WHEN** `helm template` renders a new or modified TrueCharts `HelmRelease` with its effective values
- **THEN** the rendered `Deployment` or `StatefulSet` volumes `tmp`, `varlogs`, and `varrun` are defined as `emptyDir: {}` without `medium: Memory`

#### Scenario: Static mountPath compliance
- **WHEN** `persistence.tmp`, `persistence.varlogs`, or `persistence.varrun` are configured in a TrueCharts `HelmRelease`
- **THEN** each entry declares a static, hard-coded `mountPath` (`/tmp`, `/var/logs`, `/var/run`) without Helm template expressions referencing container environment variables

### Requirement: In-memory emptyDir usage is limited to justified exceptions
Volumes configured with `emptyDir.medium: Memory` SHALL be restricted to narrow, justified cases:
- POSIX shared memory (`/dev/shm`),
- ephemeral secrets, tokens, or projected certificates that should not be written to node disk (for example, runner configuration tokens or TLS/PKI bundles), or
- workloads where disk backing causes a documented functional failure and memory usage is explicitly bounded and justified in a manifest comment or design doc.

#### Scenario: Retaining /dev/shm on Memory medium
- **WHEN** a TrueCharts workload mounts `/dev/shm` (`devshm`)
- **THEN** keeping `emptyDir.medium: Memory` for `devshm` is permitted without violation

#### Scenario: Unjustified Memory medium on general-purpose storage
- **WHEN** a new or modified manifest configures `emptyDir.medium: Memory` for `/tmp`, `/var/logs`, `/var/run`, `/transcode`, or application cache/data directories without a documented exception
- **THEN** the manifest fails review against this standard and must be switched to disk-backed `emptyDir` or PVC storage

### Requirement: Pre-deployment template verification checks for unintended Memory mounts
Before committing or deploying a new or modified HelmRelease or local chart, rendered Kubernetes manifests SHALL be verified to confirm no unintended `emptyDir.medium: Memory` volumes are introduced.

#### Scenario: Validating a HelmRelease before rollout
- **WHEN** a change adds or edits a `HelmRelease` or chart under `apps/` or `charts/`
- **THEN** running `helm template` (with the release's effective values) confirms the only `emptyDir.medium: Memory` volumes present are explicitly allowed exceptions

### Requirement: Documented agent and contributor guidance
The repository's always-loaded agent instruction files (`.agents/AGENTS.md` and `CLAUDE.md`) and TrueCharts guidance skill (`.agents/skills/truecharts-helm/SKILL.md`) SHALL explicitly document the workload RAM-reduction standard, the TrueCharts override snippet, allowed exceptions, and the cluster audit command.

#### Scenario: AI agent or contributor consults repository instructions
- **WHEN** an AI agent or contributor reads `.agents/AGENTS.md`, `CLAUDE.md`, or `.agents/skills/truecharts-helm/SKILL.md`
- **THEN** the guidance clearly states the default preference against `emptyDir.medium: Memory`, shows the exact `medium: ""` override block for TrueCharts `tmp`/`varlogs`/`varrun`, lists the permitted exceptions, and provides the verification/audit commands

### Requirement: Read-only cluster auditability for Memory emptyDir drift
The repository documentation SHALL include a read-only `kubectl` audit command that enumerates live `Deployment` and `StatefulSet` workloads mounting `emptyDir.medium: Memory` volumes so operators can identify legacy defaults and verify compliance after rollouts.

#### Scenario: Auditing live cluster workloads
- **WHEN** an operator runs the documented read-only `kubectl` audit command against the cluster
- **THEN** the output lists each `Deployment` and `StatefulSet` namespace/name alongside every volume configured with `emptyDir.medium: Memory`
