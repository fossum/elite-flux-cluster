# Proposal

## Why

Cluster nodes have modest memory capacity (`elite3` has ~`16 GiB`, `elite1`/`elite2`/`elite4`/`elite5` have ~`32 GiB` allocatable RAM), yet TrueCharts `common`-library Helm charts silently mount `/tmp`, `/var/logs`, `/var/run`, and sometimes `/transcode` as RAM-backed `emptyDir` (`medium: Memory`). Because `emptyDir` contents survive container restarts within the same pod and count against memory headroom, killed jobs can leak gigabytes of RAM — demonstrated on `media/plex`, where 17 leaked `/tmp/pms-*/EasyAudioEncoder/` directories accumulated `2.0G` in `tmpfs` and contributed to repeated `OOMKilled` crashes under an `8000Mi` limit.

Establishing a durable RAM-reduction standard ensures future deployments, chart edits, and agent-authored manifests avoid unnecessary RAM-backed ephemeral storage by default.

## What Changes

- Define a new `workload-ram-hygiene` specification establishing repository-wide standards for preferring disk-backed or PVC-backed ephemeral storage over RAM-backed `emptyDir` (`medium: Memory`).
- Document the standard and TrueCharts `common` override pattern (`medium: ""` for `tmp`, `varlogs`, and `varrun`, static `mountPath`s, and narrow justified exceptions such as `/dev/shm` and in-memory secret projections) in `.agents/AGENTS.md`, `CLAUDE.md`, and `.agents/skills/truecharts-helm/SKILL.md`.
- Define a repeatable validation check (`helm template` verification and cluster audit command) so new/modified workloads are confirmed free of unintended `medium: Memory` volumes before rollout.
- Capture `media/plex` as the reference implementation pattern (`persistence.tmp`, `persistence.varlogs`, `persistence.varrun` set to `medium: ""`; `/transcode` on TrueNAS NFS PVC; `/dev/shm` retained on `medium: Memory`).
- **Out of scope**: Bulk-retrofitting the ~26 other existing TrueCharts workloads (`default/bad-employee-bad-employee-bot`, `finance/*`, `games/*`, `home/mosquitto`, `infrastructure/cloudflare-ddns`, `infrastructure/redis`, `media/jellyfin`, `mirrors/apt-cacher-ng`, `storage/minio`, `torrents/*`, `web-services/*`). Existing workloads should adopt this standard opportunistically when next modified or via a dedicated follow-up change.

## Capabilities

### New Capabilities
- `workload-ram-hygiene`: Repository and deployment standards requiring disk-backed or PVC-backed storage over RAM-backed `emptyDir` (`medium: Memory`) for ephemeral, scratch, temp, transcode, log, and runtime mounts across new and modified Kubernetes workloads, including documented exceptions, agent instructions, and validation checks.

### Modified Capabilities
<!-- None. No existing OpenSpec capability covers workload RAM or emptyDir medium policies. -->

## Impact

- **Documentation / agent rules** (when applied): `.agents/AGENTS.md`, `CLAUDE.md`, and `.agents/skills/truecharts-helm/SKILL.md`.
- **Future workloads & chart edits**: All newly added or updated HelmReleases (especially TrueCharts charts) and local charts under `charts/`.
- **Validation workflow**: Adds a `helm template` check (and optional cluster audit command) to standard pre-commit/rollout verification.
- **No breaking changes**: Purely policy, documentation, and forward-looking manifest requirements; existing running workloads are untouched until modified.
