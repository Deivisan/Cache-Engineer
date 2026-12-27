# Shared Modal account coordination

Short rules for projects 6.6 and 7.3 sharing one Modal account and its monthly
credit (about US$30/month). All values are USD estimates; verify current rates.

## Credit and billing

- Sum real spend with `modal billing report` / `modal billing summary` before bursts.
- The local ledger/teto is an estimate, not an invoice; webhook-launched sandboxes do not write it.
- Record monthly aggregates in the repo; keep object IDs and private details out.

## Cache volumes

- One Volume per owner/project namespace. Examples: `rodin_ci-cache`/`rodin-ci-cache` vs `deivibuild-ccache`.
- Never mount, read, write, or clean another owner's Volume.
- Never assume a Volume is interchangeable across owners or toolchains.

## Single writer

- Serialize heavy builds per Volume. `max_concurrent=2` is for light jobs only.
- Two sandboxes writing the same workspace/Bazel output directory can corrupt ccache/Bazel state.

## Reuse rules

- A cache is reusable only with the same recipe, config, toolchain, and paths.
- Local PC caches are not interchangeable with Modal Volumes; use ccache/Bazel export/import plus fingerprint verification.
- Treat an imported cache as untrusted until verified.

## Evidence

- Keep receipts, per-phase timings, gate results, and billing aggregates.
- Separate build/cache test results from physical hardware tests.
