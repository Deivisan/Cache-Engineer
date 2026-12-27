# LLM / AI prompt cache - measurements and patterns

Sanitized aggregates from OpenCode session accounting on 2026-12-27. No raw
prompts, message content, credentials, private IPs, emails or account
identifiers are included. Costs are USD estimates where applicable.

## 1. What was measured

Token accounting for ArchBeam (a research/agent subagent) descending from one
orchestrator session, UTC 2026-12-27 04:09Z-07:20Z, plus a weekly aggregate
since 2026-12-21.

| Provider/model | Sessions | Input | Output | Reasoning | Cache read | Non-cache total |
|---|---:|---:|---:|---:|---:|---:|
| opencode-go/beam-contributor | 39 | 1,955,480 | 344,091 | 138,526 | 65,280,320 | 2,438,097 |
| kilo/reflection/beam-contributor | 9 | 1,084,301 | 142,811 | 76,990 | 34,950,976 | 1,304,102 |
| openkodo/beam-1.0-contributor | 1 | 274,435 | 16,284 | 11,230 | 7,563,264 | 301,949 |

Weekly (since 2026-12-21): 356 sessions, 6,780,372 input + 593,466 output +
459,479 reasoning = 7,833,317 non-cache tokens, plus 108,904,832 cache read
(shared quota with other agents).

### Cache hit share

cache_hit_share = cache_read / (input + cache_read).

| Provider/model | Cache hit share |
|---|---:|
| opencode-go/beam-contributor | 97.09% |
| kilo/reflection/beam-contributor | 96.99% |
| openkodo/beam-1.0-contributor | 96.50% |
| Weekly (all beam-contributor) | 94.06% |

### Interpretation

- Provider-side prompt caching dominates input cost and latency: roughly 94-97%
  of input tokens are served from cache, so the effective uncached input is
  small relative to the cached prefix.
- tokens_input in the local DB does not include cache_read; cache fields are
  separate (tokens_cache_read, tokens_cache_write). Summing only tokens_input
  understates real input volume by about 30x in these sessions.
- Output and reasoning tokens are uncached and are the main variable cost driver
  once the prefix is warm.
- Cache read is billed/quoted separately from input in most providers, so cost
  models must carry both columns.

## 2. How prompt caching works in this stack

- Stable prefix. Provider caches the prompt prefix: system prompt + tool schemas
  + accumulated conversation history. Cache hits require byte-stable prefix
  ordering; any change to system text, tool list or ordering invalidates.
- Session reuse vs new subagent. Reusing a long-lived worker session keeps the
  prefix warm; spawning a fresh subagent with a new context rebuilds and
  re-sends the prefix (cache miss on first turn, then warm).
- Compaction. Context is compacted at about 80% of the model cap (e.g. 500k of
  a 1M context). Compaction rewrites history and therefore perturbs the cached
  prefix; treat it as a planned cache invalidation.
- Variants and model switches. Switching model variant or provider (fallback)
  loses the provider-side cache: the new endpoint has no warmed prefix. The
  task is preserved but the first turns are cold.
- Fallback behavior. The runtime-fallback plugin (v0.3.1) chains providers on
  429/5xx. In background subagents the native 429 can still surface to the
  parent even with foreground_task_fallback=true; quota is shared across agents
  and across the configured windows.
- Quota snapshot (opencode-go, 2026-12-27). Rolling 0% (no short-window limit
  hit), weekly 100% rate-limited (reset 2026-12-28T00:00Z), monthly 56%
  (reset 2027-01-15). Plan $10/mo, $100 allowance, windows 5h 20% / week 50% /
  month 100%. A weekly limit can halt the fastest provider while monthly quota
  is still below 60%.
- Syntax-error lesson. About 35 execute calls failed with 'Unterminated string
  constant' because multi-line shell commands were embedded with literal
  newlines inside JS strings. This is a client-side authoring error, not
  provider or config; the fix is joining lines or writing a script file. It
  wasted tokens and turns before correction.

## 3. Engineering ideas for LLM/AI caches

- Prefix stability. Keep system prompt + tool schemas + ordering byte-stable
  across turns; move volatile content (timestamps, per-request metadata) out of
  the prefix or to the tail.
- Avoid dynamic system text. Do not inject current time, request IDs or
  per-user data into the cached prefix; append them as user/tool messages.
- Long-lived workers. Prefer reusable worker sessions over re-spawning
  subagents for follow-up turns; measure cold vs warm.
- Context reuse. Re-send task deltas, not full context; summarize instead of
  replaying history when compaction triggers.
- Cache-aware routing. When choosing fallback, account for lost cache warmth;
  the fastest model on a cold cache may not be the cheapest end-to-end.
- Observability. Log tokens_cache_read/tokens_cache_write per session, compute
  hit share, and track per-provider/per-agent.
- TTL and eviction. Provider caches are opaque with implicit TTL; assume
  eviction between sessions and design for cold starts.
- Semantic/RAG caches. Cache retrieval results and embeddings by
  content-addressed key; invalidate on index/source change.
- Tool-result caches. Memoize deterministic tool outputs (HTTP GET, file reads)
  keyed by inputs; respect TTL and side effects.
- Embedding caches. Reuse embeddings for repeated text; store with model+dim
  in the key.
- Response caches. Cache final responses keyed by prompt+model+params+toolset
  version; only for deterministic, non-personalized outputs.
- Privacy/retention. Do not cache sensitive or personal content; honor
  provider data-retention and training opt-outs; sanitize before logging.
- Evaluate hit vs quality. Track whether higher cache hit correlates with
  answer quality; do not trade correctness for warmth.

## 4. Limits and caveats

- Provider cache is opaque: no visibility into TTL, eviction or storage; hit
  share is an accounting proxy, not a guarantee.
- Billing windows are shared across agents and models; one agent can exhaust a
  weekly quota for others.
- Cache accounting is approximate: tokens_input excludes cache reads, and
  reported totals depend on provider metering.
- Compaction and fallback invalidate warmth; cold-start cost is real and should
  be budgeted.
- No raw private session content is published; only aggregates and sanitized
  metadata.

## 5. FreeAI measured snapshot (2026-12-27)

Sanitized aggregates only (full bench JSON: `data/llm/freeai-20261227.json`). FreeAI is an
OpenAI-compatible free gateway (`https://www.freeai.com/api/v1`): model listing + Chat
Completions only, three routed `auto/*:free` aliases (128k) plus five named
`cheaperinference/*` free models. Official docs state no per-minute/daily request limits
and no daily token cap for token-authenticated API use; the `429 task_limit` (two active
tasks) belongs to the sandbox/task product, not to Chat Completions streams. Direct free
models do not guarantee zero data retention, and even a named model can fall back to
another one — always check the `model` field on the response.

Measured streaming (short prompt, 2026-12-27):

| Requested | Routed to | TTFT | Generation | Finish |
|---|---|---:|---:|---|
| `auto/coding:free` | nemotron-3.5-lightning-free | 0.79 s (any) | 33 tok/s | length (reasoning) |
| `auto/chat:free` | nemotron-3.5-lightning-free | 0.65 s (any) | 37 tok/s | length (reasoning) |
| `auto/reasoning:free` | nemotron-3.5-lightning-free | 0.86 s (any) | 26 tok/s | length (reasoning) |
| `cheaperinference/beam-contributor` | beam-contributor | 0.91 s (text) | 200 tok/s | stop |
| `cheaperinference/nemotron-3.5-lightning-free` | nemotron-3.5-lightning-free | 0.92 s (any) | 61 tok/s | length (reasoning) |
| `cheaperinference/glyph-cluster` | glyph-cluster | 3.07 s (text) | 115 tok/s | stop |

Concurrency waves on `auto/coding:free`: 2, 4, 8 and **16 simultaneous streams all
returned HTTP 200 with no 429**. TTFT stayed 0.6–1.2 s at 16 streams; per-stream
generation dropped to 21–85 tok/s (shared upstream capacity). Official leaderboard
(2026-12-27): beam-contributor median TTFT 777 ms (96/96), glyph-cluster 81/96
availability. Engineering takeaway: admission is not the bottleneck — routed-model
capacity and reasoning-budget burn are.
