# 19 — Resource, inference and performance budgets

RATCHET must **never become the waste it is trying to eliminate**. Budget policy is configurable per host/profile/project, observable and enforced. Initial numeric budgets below are **proposed guardrails**, not measurements or guaranteed platform limits.

## Read-only scan budgets
- Stream input; do not hold entire session corpora in memory.
- Limit worker concurrency by user config and IO capabilities; proposed safe initial default 4.
- Configurable scan size/time window/byte cap; no silent full re-index on startup.
- Use incremental cursors, versioned cached parsing, idempotent commit and visible progress.
- Pause/resume and scheduling; do not run heavy scans while OMP is latency critical unless enabled.

## Model-analysis budgets
Default external inference **off**, token allowance **zero**. Opt-in requires provider/model, data classification, redaction, per-run + daily token caps, cost estimate, stop-on-budget, cache key and retention. Max-evidence packet size independent of original transcript length; truncate with explicit "insufficient context" warning. A new LLM pass should have documented expected value, not be called for every error.

## Live observer budgets
Tool hooks should perform O(1) or bounded work, enqueue small metadata, and return without waiting for classification. Fixed queue length, backpressure and dropped-event telemetry; fail open to normal OMP operation. Disable or degrade on CPU/latency pressure. Benchmark overhead vs OMP baseline.

## DB and storage
Dedicated SQLite index with configurable retention and backup. Hash/deduplicate event identities, clean stale derived caches, and never store full tool results by default. Report DB growth per 10k calls and WAL checkpoint/backup health.

## Suggested monitored indicators
- CPU time / scan MB and peak RSS; parser throughput.
- Queue depth/drop count / hook p50,p95 duration.
- Import gap percentage / skipped and opaque events.
- Detector throughput and false-positive feedback.
- Bytes of user data retained in derived DB.
- Inference tokens/cost spent **by RATCHET**.
- Gross observed opportunity versus **net measured improvement**.
- Unstable/read-only fallback count and recovery time.

## Adaptive throttling
Back off if session writer is active or storage/CPU contention detected; use snapshot-safe reads. Prioritize changed sessions and high-confidence cheap detectors. Avoid opportunistic "always analyze everything" loops. If budget exhausted, show pending work and safe delay, never hide incomplete coverage.
