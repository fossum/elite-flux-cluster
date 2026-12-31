# Design

## Context

See [proposal.md](./proposal.md) — Why for motivation.

Empirical facts observed in this cluster:
- Always-on node allocatable RAM: `elite3` ~`16 GiB`; `elite1`, `elite2`, `elite4`, `elite5` ~`32 GiB`.
- TrueCharts `common` library defaults (`oci://oci.trueforge.org/truecharts/plex:22.10.6` and sibling charts) automatically inject four `emptyDir` volumes with `medium: Memory` and `sizeLimit: <containerMemoryLimit>`: `devshm` (`/dev/shm`), `tmp` (`/tmp`), `varlogs` (`/var/logs`), and `varrun` (`/var/run`).
- A live cluster audit found **26 Deployments and 1 StatefulSet** (`infrastructure/redis`) carrying TrueCharts' `devshm tmp varlogs varrun` `Memory` mounts, plus non-TrueCharts exceptions (`gitlab/*`, `gitlab-runner/*`, `observability/*`) that use `Memory` for projected certs/configs/secrets.
- `emptyDir` volumes survive container restarts inside the same pod, so crashed jobs can leak files in `tmpfs` indefinitely until the pod is replaced (`media/plex` leaked `2.0G` across 17 `/tmp/pms-*/EasyAudioEncoder/` directories and hit `oom_kill` events).
- Note on TrueCharts rendering: passing `medium: ""` with `type: emptyDir` renders clean `emptyDir: {}`. TrueCharts ignores `sizeLimit` on disk-backed `emptyDir` volumes, so `sizeLimit` should not be added to those overrides.
- `apps/media/plex/app/helm-release.yaml` already contains the reference implementation (pending commit/rollout at proposal time).

## Goals / Non-Goals

**Goals:**
- Codify a durable, minimal-friction RAM-reduction rule across `.agents/AGENTS.md`, `CLAUDE.md`, and `.agents/skills/truecharts-helm/SKILL.md`.
- Provide an exact, `helm template`-verified TrueCharts override snippet (`tmp`, `varlogs`, `varrun`).
- Define clear exception criteria so legitimate `tmpfs` uses (`/dev/shm`, ephemeral secrets/certs) are not broken.
- Standardize a lightweight verification check (`helm template` + read-only `kubectl` audit command).

**Non-Goals:**
- Bulk-editing the ~26 other existing TrueCharts workloads in this change (handled opportunistically on future edits or via a dedicated follow-up change).
- Changing `resources.requests`/`resources.limits` policies across the cluster.
- Moving `/tmp`, `/var/logs`, or `/var/run` onto NFS PVCs (local node disk `emptyDir` is preferred for scratch/IPC/socket compatibility; NFS PVCs are reserved for large persistent or media transcode scratch directories like Plex's `/transcode`).
- Disabling or altering `devshm` (`medium: Memory`).

## Decisions

### 1. Local disk-backed `emptyDir` (`medium: ""`) over NFS for `/tmp`, `/var/logs`, and `/var/run`
- **Rationale**: Eliminates RAM consumption and cross-restart `tmpfs` leak impact on memory limits without introducing NFS latency, file-locking bugs, or POSIX socket/PID incompatibilities in `/var/run`. Node root disks already have Kubelet image GC and eviction thresholds defined in the `node-storage-hygiene` spec.
- **Alternative considered**: Backing `/tmp` with a `truenas-nfs-api-csi` PVC. Rejected for general `/tmp` and `/var/run` due to POSIX socket/lock fragility and unnecessary network I/O; kept for large media transcode mounts such as Plex's `/transcode`.
- **Alternative considered**: Raising `resources.limits.memory` instead. Rejected as primary fix because it masks leaks and exhausts scarce node RAM.

### 2. Explicit `medium: ""` overrides with static `mountPath`s in TrueCharts HelmReleases
- **Rationale**: Tested directly against `oci://oci.trueforge.org/truecharts/plex:22.10.6`: setting `type: emptyDir`, static `mountPath`, and `medium: ""` reliably outputs `emptyDir: {}` with no `medium: Memory` and satisfies the `truecharts-helm` static `mountPath` rule.
- **Alternative considered**: Relying on `medium: null`. `medium: ""` is explicit in YAML merge behavior across Helm versions and survives `--set`/YAML deep merges cleanly.

### 3. Forward-looking policy + opportunistic migration (no bulk retrofit)
- **Rationale**: Matches user intent ("specified for future development") and avoids unnecessary pod restarts across 26+ healthy workloads in a single change.
- **Alternative considered**: Retrofitting every TrueCharts app immediately. Deferred to a separate opt-in follow-up change if desired.

### 4. Omit `sizeLimit` on TrueCharts disk-backed `emptyDir` overrides
- **Rationale**: TrueCharts `common` ignores `sizeLimit` when `medium` is empty (verified via `helm template`). Documenting this avoids misleading dead fields in HelmReleases.

### 5. Keep guidance concise across three canonical files
- **Rationale**:
  - `.agents/AGENTS.md` — always-loaded concise rule (new numbered section under Key Patterns & Conventions).
  - `CLAUDE.md` — short pointer/summary matching the repo's existing pattern (mirroring how `ai-python-runner` documents rules in both files).
  - `.agents/skills/truecharts-helm/SKILL.md` — exact copy-pasteable TrueCharts YAML snippet and verification command where agents look when editing TrueCharts charts.

## Risks / Trade-offs

- **Node disk pressure from runaway `/tmp` writes** → Mitigation: Kubelet image GC (`75%→65%`) and `nodefs` eviction thresholds (`15%` soft / `10%` hard) already govern node root disks (`node-storage-hygiene`). For workloads with heavy scratch I/O (e.g., transcoding), route the scratch path to a dedicated PVC (like `plex-transcode`).
- **Slightly slower scratch I/O on local disk vs RAM** → Mitigation: Acceptable trade-off on memory-constrained nodes; `/dev/shm` stays on `medium: Memory` for true IPC shared memory.
- **Workload restart leaks on disk `emptyDir`** → Mitigation: Disk-backed `emptyDir` still survives container restarts within the same pod, so periodic pod recreation or app-level temp cleanup remains relevant for long-lived crashing pods, though leaks no longer trigger container `OOMKilled`.
- **Policy drift across new PRs/agents** → Mitigation: Rules live in always-loaded agent instruction files plus the TrueCharts skill, backed by a read-only `kubectl` audit command.

## Migration Plan

1. Update `.agents/AGENTS.md`, `CLAUDE.md`, and `.agents/skills/truecharts-helm/SKILL.md` with the `workload-ram-hygiene` rule, TrueCharts snippet, exceptions, and verification/audit commands.
2. Confirm `apps/media/plex/app/helm-release.yaml` matches the reference pattern and passes `helm template` validation (already edited locally; reconcile/verify after commit/push).
3. Run the read-only cluster audit command to record the baseline of remaining legacy `medium: Memory` workloads (for visibility only; do not modify them in this change).
4. **Rollback**: Documentation-only edits revert cleanly via `git revert`; any workload override reverts by removing the `tmp`/`varlogs`/`varrun` blocks (restoring TrueCharts defaults).
