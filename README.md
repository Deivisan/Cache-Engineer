# Cache Engineer

Notes, measurements, data and ideas about **cache engineering** — covering:

- **LLM / AI caches**: provider prompt caching, token accounting, session/context reuse, cache-aware routing and fallback, agent orchestration.
- **Build / runner caches**: ephemeral CI runners backed by persistent volumes, ccache/Bazel/Kleaf action caches, warm vs cold builds, cost and invalidation models.

This repository is a working knowledge base: it records what was actually measured, the raw aggregate data behind the numbers, and the ideas/experiments worth trying next. Everything here is sanitized: no credentials, tokens, private IPs, emails or raw private logs.

## Why this exists

Caching is usually treated as a switch ("enable cache"). In practice it is an engineering discipline:

1. **What is cached** — provider KV/prompt cache, response cache, tool-result cache, ccache, Bazel action cache, container layers, workspace snapshots, persistent volumes.
2. **What invalidates it** — prompt prefix changes, model/provider switches, kernel config toggles, toolchain changes, path changes, volume inode limits.
3. **What it costs** — cold builds and failed runs dominate spend; warm executions are often 10–20× cheaper.
4. **How to observe it** — token cache fields, cache hit ratios, run receipts, billing resource reports, cache health checks.

## Contents

| Path | What it covers |
|---|---|
| [docs/llm-cache.md](docs/llm-cache.md) | LLM/AI cache measurements (prompt cache tokens, hit ratios, provider quota) and engineering patterns. |
| [docs/runner-cache.md](docs/runner-cache.md) | Build-runner cache architecture, cold vs warm measurements, Modal cost model, cache invalidation and lessons. |
| [docs/ideas-and-roadmap.md](docs/ideas-and-roadmap.md) | Cross-cutting backlog: ideas, status (measured/proposed) and next experiments. |
| [docs/coordination.md](docs/coordination.md) | Shared Modal account coordination: separate cache volumes, single writer, billing-led budget. |
| [data/llm/](data/llm/) | Sanitized token/cache measurements and quota snapshots. |
| [data/runner/](data/runner/) | Sanitized run timings, cost model, billing aggregates and cache layout. |

## Headline measurements (2026-12-27)

### LLM prompt cache

| Provider/model | Sessions | Input | Output | Reasoning | Cache read | Non-cache total |
|---|---:|---:|---:|---:|---:|---:|
| opencode-go/beam-contributor | 39 | 1,955,480 | 344,091 | 138,526 | 65,280,320 | 2,438,097 |
| kilo/reflection/beam-contributor | 9 | 1,084,301 | 142,811 | 76,990 | 34,950,976 | 1,304,102 |
| openkodo/beam-1.0-contributor | 1 | 274,435 | 16,284 | 11,230 | 7,563,264 | 301,949 |

- Cache reads were ~97% of input tokens in these sessions.
- Provider quota is shared across agents and has rolling/weekly/monthly windows; a weekly limit can stop the fastest provider while monthly quota is still below 60%.
- Fallback across providers preserves the task but loses provider-side prompt cache warmth; the cache-aware choice is not always the fastest model.

### Runner/build cache

- Cold full kernel build (pinned recipe, ~1012 modules): **~42 min ≈ US$5.3**.
- Warm rebuild from the persistent volume cache: **128 s ≈ US$0.27** (≈20× cheaper marginal cost).
- Warm phase breakdown: preflight 1.1 s, sync 13.3 s, config 34.5 s, core 26.5 s, vendor 50.2 s, verify 2.7 s.
- Cache invalidation is real: changing kernel config (e.g. debug/printk settings) rebuilds actions; source-only patches reuse most of the cache.
- Ephemeral runners + persistent volume is a strong pattern, but **cache volume limits matter**: a v1 volume hit a 500k-inode limit and failed with ENOSPC despite free space; v2 has no such limit.
- Cost is per core-hour + GiB-hour, not per run: 32 vCPU/128 GiB = US$7.61/h; 16/64 = US$3.81/h; 8/32 = US$1.90/h. `jobs` is thread count, not vCPU count.

## Engineering principles distilled

1. **Measure cold and warm separately** — a cache only matters if warm runs are measured and cheap.
2. **Failures are paid work** — smoke-test cheap phases before heavy builds; never auto-retry expensive runs.
3. **Invalidate on inputs, not intuition** — config, toolchain, paths and model/provider all change cache keys.
4. **Cache is data** — receipts, logs, timings and billing reports belong next to the cache, with retention/eviction rules.
5. **One namespace per project** — avoid cross-project cache pollution and make spend visible per project.
6. **Cache-aware orchestration** — stable prompt prefixes, session reuse, and explicit cost of switching providers/models.
7. **Prefer prewarm over surprise** — fill the cache with a cheap/slow run when inputs change, so user-facing executions are warm.

## Reproducibility and data notes

- Data comes from local run receipts, OpenCode session token accounting and Modal billing reports; only aggregates are published.
- Costs are USD estimates from published Modal sandbox rates at measurement time; check current rates before planning.
- Private paths, hostnames, IPs and account details are intentionally removed.

## Status

Living document. New measurements and experiments will be added as they happen.
