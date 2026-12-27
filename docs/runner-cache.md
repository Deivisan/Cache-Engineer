# Runner Cache on Modal

Measured on 2026-12-27. Build-only (HW0); physical tests not executed (`physical_test: NOT_TESTED`). Costs in USD.

## 1. Architecture

- **Ephemeral self-hosted GitHub Actions runner** on Modal Sandbox, one sandbox per job. GitHub `workflow_job` webhook -> Modal Function (HMAC verified, repository allowlist, pool labels) -> `Job.create` -> sandbox with JIT runner config -> one job -> sandbox exits. No polling from a local machine.
- **Webhook app**: `rodin_ci-runner-modal`; pool `rodin_ci`; labels `self-hosted,modal,x64`; `max_concurrent=2`; `idle_timeout=3600`; `min_containers=0`, `buffer_containers=1`; default job shape 32 CPU / 128 GiB; runtime VM enabled for netlink/Docker-dependent tests. Image `rodin_ci-job` is Arch-based with the CI toolchain (clang, lld, ccache, make, bc, bison, flex, perl, cpio, zstd, libelf, pahole, rsync, lz4, xz, diffutils, dtc, go, nodejs, python, git, docker/docker-buildx), `en_US.UTF-8` locale, and actions-runner pinned to `2.339.1` (2.336.0 is rejected as deprecated).
- **Persistent cache**: Modal Volume v2 `rodin_ci-cache` mounted at `/cache`, shared by webhook jobs, the CLI launcher, and the queue. Volume v1 has a hard limit of 500,000 inodes (files + dirs + symlinks); v2 has no file-count limit. The kernel tree plus Bazel output/sandbox reached 497,767/500,000 inodes on v1 and failed with ENOSPC while `df -h` showed 382 GiB free.
- **Cache namespaces**:
  - global: `/cache/ccache` (`CCACHE_DIR`, max 20G), `/cache/xdg` (`XDG_CACHE_HOME`), `/cache/work`;
  - kernel project: `/cache/rodin-full166/{recipe,src,kleaf-out,kleaf-bazel-cache,logs,receipt.json,verify.json}`;
  - exported candidate artifacts when applicable: `/cache/rodin-full166/candidate-166/`.
- **Recipe and source pinning**: the recipe is a sparse checkout pinned by commit (candidate run: `4b622df6`) covering `ci/rodin/` including `rodin_image_config.py`; a `ci/rodin/full166`-only checkout broke the verify fingerprint import. The workspace is a pinned source tree (37 projects) built with Kleaf/Bazel; `jobs` is the Bazel thread count (default 32, max 64), not vCPU count.
- **Secrets**: separate Modal secrets for the job token (mounted only in job sandboxes) and the webhook HMAC secret (mounted only in the webhook function). No secret values are stored in this repository.
- **Legacy CLI path**: launcher and queue scripts remain as a manual fallback and for manual builds; the webhook is the normal CI path.

## 2. Measured runs (2026-12-27)

| Run | Shape / path | Duration | Cost | Status | Notes |
|---|---|---:|---:|---|---|
| Cold baseline (full166) | kernel64, 32 CPU / 128 GiB, Volume v2 | 2522 s | ~$5.33 | success | Cold build from empty cache. |
| Cold candidate (run 52076820344, recipe 4b622df6) | kernel64, 32 CPU / 128 GiB, Volume v2 | 2546 s | ~$5.38 | failed (verify) | Build phases rc0; verify rc1 because the fingerprint imported a file outside the sparse checkout. |
| Verify-only (run 52081874308) | kernel64, 32 CPU / 128 GiB | 126 s | ~$0.27 (~$0.3) | success | Verify rc0 in 125.6 s; `gate_pass=true`. |
| Warm rebuild (recipe 4b622df6, jobs=32) | kernel64, 32 CPU / 128 GiB | 128.4 s | ~$0.27 | success | `gate_pass=true`, 1012 staging modules. |
| Volume v1 ENOSPC (run 52066903190) | kernel64, 32 CPU / 128 GiB, Volume v1 | 766.2 s | ~$1.62 | failed | Vendor rc36: 497,767/500,000 inodes used. |
| PR #617 run 1 | heavy, 32 CPU / 128 GiB | 330 s (5.5 min) | ~$0.70 | failed | Image lacked `diffutils`/`dtc`; fixed. |
| PR #617 run 2 (run 52064512316) | heavy, 32 CPU / 128 GiB | 187 s sandbox / 139 s job | ~$0.40 | success | 7,643 swarm tests in 111.2 s; ephemeral runner removed after the job. |
| Short failures (preflight/smoke, runner 2.336.0 deprecated) | 32 CPU / 128 GiB | seconds to <5 min | negligible to small | failed | Fail fast; pinned runner 2.339.1 and completed the image package list. |

### Warm rebuild phases (`vol-receipt.json`)

| Phase | rc | Wall time |
|---|---:|---:|
| preflight | 0 | 1.1 s |
| sync | 0 | 13.3 s |
| _config | 0 | 34.5 s |
| core | 0 | 26.5 s |
| vendor | 0 | 50.2 s |
| verify | 0 | 2.7 s |
| **total elapsed** | 0 | **128.4 s** |

Warm `verify` (2.7 s) checks existing outputs; the standalone verify gate took 125.6 s (126 s run). Cold candidate phases: preflight 0.8 s, sync 10.4 s, _config 117.6 s, core 410.1 s, vendor 2004.6 s, verify rc1. Volume v1 ENOSPC phases: preflight 0.1 s, sync 282.1 s, _config 87.4 s, core 285.0 s, vendor 111.7 s (rc36).

### Session cost

| Component | Cost today |
|---|---:|
| `rodin_ci-runner-modal` (webhook pool) | $14.45 |
| `rodin-ci-runner` (legacy launcher/queue app) | $2.32 |
| Volume helper (`rodin-vol-peek`) | $0.02 |
| **Runner/cache session total** | **$16.78** |
| Workspace metered today | $21.19 |
| Another workspace app (outside this session) | $4.41 |
| Billing summary | metered $21.46 / credits -$21.45 / billed $0.00 |

The session spent $16.78 of the $21.19 workspace metered total (~79%). Failure cost dominates cold builds: failed runs pay full sandbox time and still perform cold work. A 32 CPU / 128 GiB sandbox costs $7.6128/h ($0.127/min), so a 15-minute failed run costs ~$1.90. Examples: the cold candidate verify crash consumed a ~$5.38 cold run (cache survived, but a standalone verify still cost 126 s / $0.27); the Volume v1 ENOSPC run burned 766 s / $1.62 before migration; PR #617 run 1 cost $0.70 versus $0.40 for the successful run. An automatic retry would multiply these losses, so retries are not automatic.

## 3. Cost model

Rates from `modal billing rates`: CPU `$0.1419/core/hour`, memory `$0.024/GiB/hour`. Formula: `cost_usd = hours * (cpu_cores * 0.1419 + memory_gib * 0.024)`.

| Shape | Rate-derived $/h | Preset / configured $/h | Timeout | Max per run |
|---|---:|---|---:|---:|
| 4 CPU / 8 GiB | $0.7596 | `swarm` $0.95 configured | 900 s | $0.19 derived / $0.24 configured |
| 8 CPU / 32 GiB | $1.9032 | - | - | - |
| 16 CPU / 64 GiB | $3.8064 | - | - | - |
| 32 CPU / 128 GiB | $7.6128 | `heavy` $7.62; `kernel64` $7.62 | 1800 s / 7200 s | $3.81 / $15.23 |

- `jobs` is the Bazel thread count (default 32, max 64); it does not change sandbox vCPU count. The `swarm` preset configured estimate ($0.95/h) is higher than the rate-derived value ($0.76/h); use rate-derived values for measured billing and configured values for guard estimates.
- **Billing resource proof**: `rodin_ci-runner-modal` CPU cost $8.6459 / $0.1419 = 60.93 core-hours; memory cost $5.7986 / $0.024 = 241.61 GiB-hours. Ratio = 3.97 GiB/core (~4 GiB/core), confirming a 32 vCPU / 128 GiB shape. 60.93 core-hours / 32 vCPU = 1.904 h, about 114 minutes of sandbox time today.
- Measured costs follow the formula: 2522 s -> $5.33; 2546 s -> $5.38; 128.4 s -> $0.27; 126 s -> $0.27; 766.2 s -> $1.62; 187 s -> $0.40; 330 s -> $0.70.
- Budget: the CLI queue guard defaults to $25/month against a local estimated ledger. Webhook-launched sandboxes do not write that ledger, so `modal billing report --json` is the billing source of truth.

## 4. Cache engineering lessons and patterns

- **Cold vs warm**: 2546 s / $5.38 cold versus 128.4 s / $0.27 warm, about 20x lower time and marginal cost. Persisting the volume across ephemeral sandboxes is the main lever.
- **Invalidation**: kernel config changes (for example `DYNAMIC_DEBUG`, `LOG_BUF_SHIFT`) invalidate the action cache broadly and force a near-cold rebuild. Source-only patches reuse ccache/Bazel action cache and rebuild incrementally. Batch source-only changes; treat config changes as planned cold runs.
- **Action cache vs output dir**: keep both `kleaf-bazel-cache` (action cache; expensive to rebuild) and `kleaf-out` (derived outputs and staged artifacts) in the volume. Losing the action cache turns a 2-minute warm rebuild into a ~42-minute cold run.
- **Prewarm with a smaller sandbox** (idea, not yet measured): vendor dominates the warm rebuild (50.2 s of 128.4 s) and is serial, so a smaller shape such as 8 CPU / 32 GiB ($1.90/h) may prewarm the cache cheaper than 32 CPU / 128 GiB, while the parallel core stage has similar total time. Validate with per-phase timings before adopting.
- **Volume v1 inode limit**: `df -h` can show plenty of free space while `df -i` is at 100%. Use Volume v2 for kernel/Bazel trees; keep a preflight free-space gate (>=30 GiB) and check inode usage on any v1 volume.
- **Cache health/status**: preflight validates free space, recipe commit, required sparse files (`ci/rodin/rodin_image_config.py`), and cache layout. Receipts record per-phase rc/wall time and gate results. A status script should surface last receipt age, phase durations, `gate_pass`, and volume usage.
- **Per-project namespace/volume**: use one volume per pool (`<pool>-cache`) and a project subdirectory (`/rodin-full166`) to isolate paths and quota. Serialize heavy builds (`max_concurrent=1` or a separate pool) because concurrent jobs share `/cache` and can corrupt ccache/Bazel state; webhook `max_concurrent=2` is for light jobs.
- **Budget guard/ledger**: the local ledger was empty for webhook-launched jobs, so it cannot enforce the $25/month guard on that path. Reconcile with `modal billing report --json`; keep the ledger for CLI-launched estimates only.
- **Smoke before heavy**: run `preflight` (and verify-only when build outputs exist) before a full cold run; run one full run per recipe; keep logs and receipts in the cache; never auto-retry. Verify byte differences against a reference are recorded as forensic findings, not physical test results.

## 5. Incremental cache warming and partial builds

- **Pattern**: build the cache in phases (preflight, sync, _config, core, vendor, verify) across separate runs or a smaller sandbox (8/16 vCPU), then reuse the same Volume for the final run.
- **Requirements**: same recipe, config, toolchain, and paths (content-addressed cache keys); a persistent Volume shared by all runs; **one writer per Volume/project**.
- **Single writer**: two sandboxes writing the same workspace/Bazel output directory can corrupt ccache/Bazel state. The webhook pool `max_concurrent=2` is for light jobs; serialize heavy builds (`max_concurrent=1` or a separate pool). Never run two heavy builds against the same Volume concurrently.
- **Local PC vs Volume**: a local PC cache is not interchangeable with a Modal Volume (paths and toolchain differ). Do not merge directly; use ccache/Bazel export/import plus fingerprint verification, and treat a PC-warmed cache as untrusted until imported and verified.
- **Measured example (2026-12-27, source patch)**: a pstore source patch on kernel 6.6 reused most cached actions but still rebuilt core (~296.6 s) + config (~71.8 s) + vendor (longer than the 50.2 s warm vendor). Source patches invalidate only affected actions but still cost more than a pure warm rebuild; the ~33 min vendor phase is cold-only and is not required on a warm path.

| Phase | Warm rebuild | Source-patch run |
|---|---:|---:|
| preflight | 1.1 s | not separately reported |
| sync | 13.3 s | not separately reported |
| _config | 34.5 s | ~71.8 s |
| core | 26.5 s | ~296.6 s |
| vendor | 50.2 s | > 50 s (still running) |
| verify | 2.7 s | not separately reported |

- **Smaller-sandbox prewarm**: 8 CPU / 32 GiB ($1.90/h) or 16 CPU / 64 GiB ($3.81/h) can fill cache cheaper than 32/128; validate with per-phase timings before adopting.

## 6. Data files

- `data/runner/runs-20261227.json` - sanitized run list with duration, cost, status, phases, and notes.
- `data/runner/cost-model.json` - Modal rates, presets, derived shapes, billing resource proof, and budget notes.
- `data/runner/billing-20261227.json` - sanitized aggregate billing by app, hour, and resource (object IDs removed; the other workspace app is anonymized).
- `data/runner/cache-layout.json` - volume, namespaces, paths, phases, and warm receipt summary.
