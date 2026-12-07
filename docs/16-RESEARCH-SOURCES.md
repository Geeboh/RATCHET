# 16 — Upstream research and provenance

**Research snapshot: 2026-12-07.** URLs describe upstream source **as checked then**; validate installed source and API names at M0. Do not infer compatibility from current GitHub main alone.

## Primary OMP sources
1. [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) — upstream source and license baseline.
2. [session-stats README](https://github.com/can1357/oh-my-pi/blob/main/scripts/session-stats/README.md) — incremental SQLite sync, tools/edits/followups audits, usage audit, repeated file reads and compactions. It reports using `~/.omp/stats.db` and `ss_*` table family in the documented script.
3. [Session storage/model](https://github.com/can1357/oh-my-pi/blob/main/docs/session.md) — tree/leaf semantics, versioned records, on-disk location, title slot, prompt history separation, blobs and migration behaviour.
4. [Hook event types](https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/extensibility/hooks/types.ts) — tool_call, tool_result, session and agent lifecycle events.
5. [User-facing package inventory](https://github.com/can1357/oh-my-pi/blob/main/docs/user-facing-packages.md) — `packages/stats`, dashboard/API surfaces, active profile resolver, local session scan.
6. [Stats change log](https://github.com/can1357/oh-my-pi/blob/main/packages/stats/CHANGELOG.md) — confirms ongoing format, indexing, UI and performance changes; demonstrates why adapters need version tests.

## M0 verification tasks
- Inspect exact upstream revision matching installed OMP. Record package/license lock and compatibility map.
- Read upstream parser tests and fixture corpus; compare to schema requirements in `05-EVENTS-AND-DATA.md`.
- Check current task/tool lifecycle and whether hook events include all nested/host bridge calls.
- Compare `scripts/session-stats` and `packages/stats` overlap, APIs, maintenance and any licensing restrictions.
- Validate real token accounting vs heuristic estimates on consented fixture.
- Inspect XDG/profile root resolver and incremental schema handling, including moved/archived sessions and subagent paths.
- Capture reference commit SHA + evaluation date in an ADR.

## External standards to inspect
- JSON Schema 2020-12: https://json-schema.org/draft/2020-12
- OWASP application security and CSRF: https://owasp.org/
- SQLite WAL/concurrency: https://www.sqlite.org/wal.html
- Semantic Versioning: https://semver.org/
- OpenTelemetry concepts for correlating traces: https://opentelemetry.io/docs/concepts/ (interop reference, not a mandatory dependency)

## Intellectual property
Do not copy substantial source or bundle external code into RATCHET without license review, attribution and a documented reason. This bootstrap pack contains original project specifications and pointers to upstream.
