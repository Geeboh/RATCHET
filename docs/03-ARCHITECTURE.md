# 03 — System architecture

## High-level topology

~~~mermaid
flowchart TD
  A["OMP retained sessions / optional stats"] --> B["Read-only source adapters"]
  L["Optional live OMP hook observer"] --> B
  B --> C["Normalized event log + provenance"]
  C --> D["SQLite index / incremental cursors"]
  D --> E["Deterministic detectors"]
  E --> F["Findings + cross-session patterns"]
  F --> G["Budgeted root-cause analyst"]
  F --> H["Review queue / LAN dashboard"]
  G --> H
  H --> I["Experiment laboratory"]
  I --> J{"Quality + safety gates"}
  J -- "not proven" --> K["Archive / revise"]
  J -- "proven and approved" --> R["Versioned rule registry"]
  R --> L
  R --> H
  C --> Z["Redacted diagnostics / audit trail"]
~~~

## Major components

### A. Source registry
Discover profiles and project roots using installed OMP's actual config resolver. Each source has root URI, provenance, inclusion policy, last seen, parser compat and access status. Never scan arbitrary home directories without explicit scope; support adding and excluding sources.

### B. Session/event adapters
Streaming JSONL parser that understands versioned headers/entries, title slots, parentId graph, forks, imported aliases, subagent links, tool call/result IDs, compactions and unfinished calls. Treat duplicate events and log rotation safely; unknown entries are retained as opaque metadata for later adapters. Parse newer binary/SQL storage only after documented discovery.

### C. Storage boundary
Use a dedicated RATCHET database, e.g. XDG data root `ratchet/ratchet.db`, **never write to OMP's DB**. Suggested SQLite WAL; table families:
- source / source_cursor / import_run / parser_warning
- session / branch / tool_call / tool_result / usage_sample / file_revision_hint
- finding / evidence_ref / pattern_cluster / feedback
- hypothesis / experiment / experiment_arm / measurement / decision
- rule / rule_version / rollout / rollback / audit_event
- integration / diagnostic / model_fingerprint

Store minimal derived/hashed evidence by default; original raw content remains in OMP files with access-controlled on-demand viewing. Sensitive spans must be redacted before UI/exports.

### D. Analysis pipeline
Pass 1: syntactic parsing and known safe deterministic classification.
Pass 2: session graph reconstruction and timeline ordering; event order vs wall time carefully distinguished.
Pass 3: windowed detectors with explicit prerequisites and exclusion rules.
Pass 4: cross-session pattern clustering with de-identified fingerprints; stratify by model/runtime/project/tool.
Pass 5: optional high-value LLM diagnosis from *bounded, redacted evidence packets*, disabled by default.

### E. Experimental control plane
Hypothesis registry -> preregistration -> baseline/control assignment -> evaluation -> owner review -> staged rule activation -> monitoring/rollback. Intervention events must never contaminate unlabeled baseline data.

### F. Optional thin live observer
OMP hook adapter emits small, nonblocking asynchronous events. Never intercept or rewrite events in M4. Separate a later, explicitly enabled intervention adapter from passive instrumentation. Bounded queue with dropped-event counters and circuit breaker; OMP remains usable if service is down.

### G. LAN dashboard/API
Standalone host process. Explicit authentication with scoped sessions and CSRF controls; bind to LAN interface only when user explicitly enables. Local host mode can run with least privilege; no SSH tunnelling required. Prefer read-only viewer endpoint for evidence summaries. Operations that change rules/config require owner/approval.

### H. Diagnostics
Structured JSONL audit log, metrics snapshots, correlation IDs and offline ZIP analyser. Untrusted diagnostic ZIP never triggers scripts or unbounded decompression.

## Design splits
- **Core**: parsing, detection, scoring, simulation, state machines (pure/testable).
- **Adapters**: OMP session/storage/hook, future ecosystem interop.
- **Persistence**: migrations, indexed queries, retention, versioning.
- **Control plane**: rules, experiments, feedback, deployment approvals.
- **Presentation**: CLI, LAN API and dashboard.
- **Install lifecycle**: service manager, config, update, uninstall, doctor.

## Candidate technology — subject to M0 proof
- TypeScript/Bun for primary service and integration due to OMP ecosystem fit.
- SQLite WAL for local read-optimised scans and durable index; designated single writer or careful transaction coordinator.
- React or lightweight accessible frontend bundled for offline use; choose on measured maintenance cost, not fashion.
- Optional separate Python/statistics worker *only* if required.
- JSON Schema draft 2020-12 for portable contracts; SemVer capability negotiation.

## Integration boundaries
- OMP upstream stats and session-stats remain authoritative **reference implementations**, not write targets or permanent APIs.
- Contracts are versioned, adapter errors visible, optional consumers independently upgradable.
- Avoid embedding dependencies on WEAVE/Mind/CANOPY; use export/subscribe adapters.

## Resilience/incremental strategy
- Each source cursor: stable source identity, file inode/device when available, mtime, size, bounded content fingerprint, byte offset, parser version.
- On append: parse new bytes; retain a safe partial-line buffer and only commit cursor after DB transaction.
- On rewrite/truncate/rotation/migration: version the source record and re-index affected session graph, never assume bytes beyond cursor persist.
- Deduplicate with (source version, byte offset, logical entry ID, content hash); record collisions.
- Preserve source immutable, transactional checkpoints, safe restart and disaster recovery.
