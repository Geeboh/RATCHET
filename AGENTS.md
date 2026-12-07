# Instructions to every coding agent working on RATCHET

You are implementing **RATCHET — Continuous Agent Behaviour Improvement Engine**. RATCHET optimises **agent process and tool-use behaviour**, not the product code the agent is writing. Read \`README.md\`, \`PROJECT_STATE.md\`, \`docs/00-START-HERE.md\`, \`docs/13-ROADMAP-AND-GATES.md\` and this file first. Never infer milestone completion from the presence of documentation.

## Non-negotiable engineering rules
1. **Scoped, minimal changes.** Preserve existing behaviour, never overwrite unrelated work, and inspect the repository before editing it.
2. **Read-only by default.** Initial collectors and detectors cannot modify transcripts, OMP code, project repositories or agent instructions. Do not activate tool interception in M0/M1.
3. **Truth over optimisation.** Never label a repeated action waste without evidence; account for changed files, valid retries, branching, user intervention, test outcomes and uncertainty.
4. **Traceability.** Every finding requires source URI, session/branch/tool IDs when available, source offsets, detector version, confidence and limitations. Every rule proposal links to supporting findings.
5. **Privacy and data safety.** Redact before presenting/exporting or sending to models. Never print full prompts, credentials, API tokens or tool output in logs. Treat transcripts and tool results as untrusted inputs.
6. **Token frugality.** Use incremental append indexing, bounded payloads, deterministic detectors and version-aware caches; never load complete histories into model context.
7. **Explicit safety stages.** Advisory -> shadow -> human approval -> bounded canary -> eligible automation. No untested auto-modification of OMP, arbitrary commands, model routing or system prompts.
8. **Reversible updates.** Version every rule; store before/after, owner, eligibility, evidence, test data, rollback trigger and kill switch.
9. **Accurate accounting.** Distinguish observed tokens, inferred tokens, API cost, subscription-accounting, counterfactual estimates and verified experiment improvements.
10. **Compatibility adapters.** Investigate exact installed OMP release and schemas; do not hardcode a particular JSONL version, path bucket convention, edit syntax or hook return shape.
11. **Excellent diagnostics.** Structured JSONL events for startup, config, source discovery, import, parsing, classification, exports, latency, throughput, errors and shutdown. Include `ratchet doctor` and offline diagnostic ZIP self-analysis.
12. **First-class offline/local usage.** No outbound telemetry, cloud dependency or mandatory LLM. LAN dashboard uses explicit bind/auth, never unauthenticated public bind.
13. **No sweeping rewrites or unsupported claims.** Prefer reuse of upstream OMP stats/session-stats where practical; record vendor/license/version decisions before copying source.
14. **Keep docs synchronized.** Update PROJECT_STATE.md, bootstrap/status.json, relevant ADRs, tests, migration notes and acceptance gates whenever scope or implementation changes.
15. **Tests before promotion.** Add replay fixtures and negative cases for every detector; ensure no escalation or automatic application happens on the basis of a single correlation.

## Coding baseline
- Recommended default: TypeScript/Bun for integration and service; SQLite WAL for local indexing; a separate optional Python analysis worker only where measured gains justify it. This is a **candidate architecture**; finalize in M0 after a compatibility spike.
- Separate pure parsers/detectors from IO and UI. Strongly typed schemas, explicit errors, constrained concurrency, idempotent imports, bounded-memory streaming.
- Make source adapters versioned and immutable; preserve provenance. Hash/redact raw evidence instead of copying it into the results database.
- Manage migrations transactionally. Prefer single-writer DB or proven coordination; support live writers, truncation, log rotation and forked sessions.
- If a library, component or protocol can be reused, evaluate licence, API compatibility, performance and maintenance cost before rebuilding.

## Session discipline
At session start: read state + milestone acceptance; discover OMP/environment; write a short proposed task plan. At completion: tests and evidence, file list, limitations, next action, state updates. Never claim an installer, dashboard or engine works before it exists and passes acceptance.

## Priority order
Correctness/safety -> observability/provenance -> reliability -> measurable efficiency -> elegance.
