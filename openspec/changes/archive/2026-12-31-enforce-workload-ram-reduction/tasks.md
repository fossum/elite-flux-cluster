# Tasks

## 1. Document RAM-Reduction Standard in Agent and Contributor Guidance

- [x] 1.1 Add a new `Workload RAM Hygiene (Avoiding Unnecessary tmpfs / Memory emptyDir)` section to `.agents/AGENTS.md` under `Key Patterns & Conventions` stating the default preference for disk-backed `emptyDir` (`medium: ""`) or PVC storage over `medium: Memory`, listing allowed exceptions (`/dev/shm`, ephemeral secrets/certs, explicitly bounded documented cases), and noting the `helm template` pre-deployment check; verify by reviewing `.agents/AGENTS.md` section numbering and markdown formatting.
- [x] 1.2 Add a concise `Workload RAM hygiene` subsection to `CLAUDE.md` (with summary, allowed exceptions, reference to `.agents/AGENTS.md` and `.agents/skills/truecharts-helm/SKILL.md`, and the read-only `kubectl` audit command); verify the documented audit command runs cleanly against the cluster and returns `Deployment` and `StatefulSet` volumes using `emptyDir.medium: Memory`.
- [x] 1.3 Add a new guideline section to `.agents/skills/truecharts-helm/SKILL.md` with the exact copy-pasteable `persistence.{tmp,varlogs,varrun}` override snippet (`type: emptyDir`, static `mountPath`, `medium: ""`, omitting `sizeLimit`), the `/dev/shm` exception, and the `helm template` verification command; verify the snippet matches the rendered output against `oci://oci.trueforge.org/truecharts/plex:22.10.6`.

## 2. Verify Reference Implementation and Pre-Deployment Check

- [x] 2.1 Validate `apps/media/plex/app/helm-release.yaml` as the reference implementation (`persistence.tmp`, `persistence.varlogs`, `persistence.varrun` set to `medium: ""`; `persistence.transcode` on PVC; `persistence.config` at `10Gi`) using `helm template` and `kubectl kustomize apps`, verifying `tmp`/`varlogs`/`varrun` render as `emptyDir: {}` and only `devshm` retains `medium: Memory`.
- [x] 2.2 After committing and pushing the documentation and reference manifest updates, run `flux reconcile source git cluster -n flux-system && flux reconcile helmrelease plex -n media` and confirm via the documented read-only `kubectl` audit command that `media/plex` reports only `devshm` under `emptyDir.medium: Memory` and that `plex-config` has expanded to `10Gi`.

## 3. Baseline Audit Visibility

- [x] 3.1 Run the documented read-only `kubectl` audit command across all namespaces and confirm it cleanly identifies the remaining legacy `medium: Memory` workloads without modifying them (retrofit of existing workloads remains out of scope for this change).

## Workflow follow-up

- Validate the OpenSpec change with `openspec validate enforce-workload-ram-reduction`.
- Archive the change once all tracked tasks are verified complete and sync `workload-ram-hygiene` into `openspec/specs/`.
