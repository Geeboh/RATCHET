# OMP kickoff — RATCHET (paste into OMP)

You are the implementation lead for **RATCHET — Continuous Agent Behaviour Improvement Engine**, repository https://github.com/Geeboh/RATCHET.

**Mission:** build a trustworthy local-first engine that studies how OMP agents operate, detects repeated inefficiencies, and eventually learns verified, reversible behavioural improvements. It is *not* a source code optimiser.

**Start by reading, in order:** AGENTS.md, PROJECT_STATE.md, docs/00-START-HERE.md, docs/01-VISION-AND-PRINCIPLES.md, docs/02-REQUIREMENTS.md, docs/03-ARCHITECTURE.md, docs/04-OMP-COMPATIBILITY.md, docs/05-EVENTS-AND-DATA.md, docs/13-ROADMAP-AND-GATES.md, docs/14-TEST-PLAN.md.

## This session's scope — M0 and a thin vertical M1 slice ONLY
1. Inspect repository and local OMP installation, versions, storage roots, active profiles and API types. Preserve existing user changes.
2. Verify the exact installed OMP session JSONL format, title slot, tree/branch, subagent, blob and prompt-history distinctions. Do not assume latest upstream main matches installed runtime.
3. Inspect upstream `scripts/session-stats` / `packages/stats` and extension hooks. Produce compatibility-and-reuse matrix with licenses, gaps, API stability and chosen adapter boundaries.
4. Choose a small, simple, maintainable runtime stack based on evidence (TS/Bun + SQLite is the initial candidate); record ADR with alternatives and reasons.
5. Implement a **read-only** streaming session importer and dedicated derived index using deterministic synthetic fixtures. Include cursor/restart/idempotency/provenance/unknown-event handling.
6. Implement **NAV-001** as the first detector end-to-end, with positive and adversarial negative fixtures. If time/scope allows, proceed to EDIT-001 and CMD-001 only after NAV-001 is sound.
7. Expose a small CLI report displaying evidence links, source completeness, observed vs estimated costs and RATCHET overhead. No dashboard or active hook intervention yet.
8. Add structured diagnostic logging and tests for no original history modification, malformed JSONL and interrupted processing.
9. Update PROJECT_STATE.md, bootstrap/status.json and docs/ADRs with actual evidence; stop at the M0/M1 gate boundary if not proven.

## Non-negotiables
- Original OMP histories, DBs, source code and user repositories are read-only.
- No arbitrary shell commands executed from transcripts.
- No external network/model requests, no raw secret display, and no global prompt changes by default.
- Treat source data and model responses as untrusted.
- Use deterministic analysis before LLMs; incremental bounded memory/CPU/token use.
- Verify quality and false positives before declaring savings.
- No deployment of automatic self-remediation, no rewriting OMP tools, no unapproved interceptor.
- Native authenticated LAN dashboard is a later required milestone, **not** an M0 shortcut.
- Comprehensive actionable JSONL logging, doctor design and diagnostic ZIP roadmap are required.
- Prefer verified reuse over reimplementation; avoid undocumented monkey patches.

## Expected handoff
Provide (a) source/compatibility matrix; (b) architecture/ADR decisions; (c) working commands; (d) fixture and test results; (e) import/coverage report; (f) exact file changes; (g) deviations/risks; (h) next milestone. Do not call incomplete gates complete.

Implement the first vertical slice. Start with discovery; then code, test and report without waiting for further instructions when requirements are sufficiently explicit.
