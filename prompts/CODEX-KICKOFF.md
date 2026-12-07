# Codex kickoff — RATCHET

You are operating in the root of https://github.com/Geeboh/RATCHET. Implement carefully; do not reinterpret this as a request to immediately implement every milestone.

**Read:** AGENTS.md, PROJECT_STATE.md, docs/00-START-HERE.md, docs/04-OMP-COMPATIBILITY.md, docs/05-EVENTS-AND-DATA.md, docs/06-DETECTOR-CATALOG.md, docs/13-ROADMAP-AND-GATES.md, docs/14-TEST-PLAN.md.

## Task
Complete M0 compatibility/reuse reconnaissance and a minimal, testable M1 ingestion + NAV-001 detection slice. Inspect OMP's installed source/API/session files; do not treat the upstream GitHub HEAD as proof of installed behaviour. Document data lineage and unobservable gaps. Prefer a small local TypeScript/Bun + SQLite service if verified, but justify alternatives.

## Required deliverables
- Versioned source adapters with safe parsing for JSONL and branch graphs.
- Minimal dedicated read-only-derived DB; no writes to OMP databases.
- Synthetic fixture suite covering a wrong-range read, valid reread after file change, fork, subagent, truncated line, missing tool result.
- NAV-001 finding with evidence/uncertainty, exclusions and false-positive controls.
- CLI scan/report and structured JSONL diagnostics.
- Proof of zero cloud egress and no OMP history mutation.
- Documentation update: environment/reuse matrix, ADR, PROJECT_STATE.md, bootstrap/status.json, gate evidence.

## Acceptance
Report actual commands/test outputs, not fabricated benchmarks. No LLM-dependent baseline, no agent tool interception, no auto-rule activation, no dashboard prior to M3. Preserve unrelated repository files. Keep iterative changes small. Stop if compatibility cannot be safely established and deliver a precise blocker report.
