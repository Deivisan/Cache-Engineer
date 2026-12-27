# Ideas and roadmap (cache engineering)

Cross-cutting backlog for LLM/AI caches, agent caches, runner/build caches and
cache telemetry/budget. Status values: measured (observed in data) or proposed
(not yet tried).

## LLM / AI caches

| Idea | Problem it solves | Status | Next experiment |
|---|---|---|---|
| Prompt-prefix discipline (stable system+tools+history ordering) | Cache misses from tiny prefix changes | measured | Diff prefix bytes across turns; reject volatile system text |
| Avoid timestamps/dynamic text in prefix | Implicit cache invalidation | proposed | Move volatile fields to tail; measure hit share delta |
| Keep long-lived worker sessions | Cold starts on every subagent spawn | measured | Compare reused vs fresh session hit share/cost |
| Reuse context instead of re-sending task | Repeated full-context sends | proposed | Send deltas only; measure tokens saved |
| Cache-aware routing/fallback | Switching providers loses warmth | measured | Cost model: cold-switch vs wait for reset |
| Cache observability (tokens_cache_read/write) | Blind to hit share | measured | Per-agent dashboard + alert on drop |
| TTL/eviction awareness | Assume warmth that is gone | proposed | Track first-turn hit share after idle |
| Semantic/RAG cache | Repeated retrieval cost | proposed | Content-addressed retrieval cache with invalidation |
| Tool-result cache | Repeated deterministic tool calls | proposed | Memoize HTTP/file reads with TTL |
| Embedding cache | Recompute embeddings | proposed | Store by model+dim+content hash |
| Response cache | Repeated identical prompts | proposed | Key by prompt+model+params+toolset version |
| Privacy/data-retention guardrails | Leak sensitive content | proposed | Sanitize + opt-out checks before caching |
| Evaluate cache hit vs quality | Optimize hit at cost of correctness | proposed | Correlate hit share with task score |

## Runner / build caches

| Idea | Problem it solves | Status | Next experiment |
|---|---|---|---|
| Prewarm smaller CPU (8 vCPU/32 GiB) | Surprise cold runs on user path | measured | Fill cache with cheap/slow run; time user run |
| Cache status/prewarm script | No visibility into warm/cold state | proposed | Script reports hit/miss + triggers prewarm |
| Per-project namespaces/budgets | Cross-project pollution, unclear spend | proposed | Namespace caches by project; per-project cost report |
| Content-addressed cache keys | Over/under-invalidation | measured | Key on config+toolchain+paths+inputs |
| Cache hit dashboards | No trend visibility | proposed | Daily hit/miss + cost per run |
| Eviction/GC policy | Volume fills up (inode limits) | measured | Set retention; test 500k inode limit (v1 vs v2) |
| Snapshot/restore of warm volumes | Rebuild after volume loss | proposed | Snapshot warm volume; restore and time build |
| Cache-aware scheduling | Heavy builds contend with cache fill | proposed | Schedule prewarm off-peak; avoid concurrent heavy |
| Fail cheap phases first | Pay for full build then fail | measured | Smoke-test config/preflight before core build |
| Measure cold and warm separately | Cache value unproven | measured | Always report both; gate on warm cost |

## Telemetry / budget

| Idea | Problem it solves | Status | Next experiment |
|---|---|---|---|
| Per-run receipts (timings, cache hit) | No evidence trail | measured | Store receipts next to cache with retention |
| Billing resource reports | Cost surprises | measured | Monthly cost per cache + project |
| Quota-aware orchestration | Weekly limit halts fastest provider | measured | Route around exhausted windows; wait vs switch |
| Concurrency limits per provider | 429 under load | measured | Cap workers per provider; backoff on 429 |
