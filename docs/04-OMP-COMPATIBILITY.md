# 04 — OMP compatibility and upstream reuse audit

**Verify against the installed OMP revision before coding.** The links below were reviewed on 2026-12-07; their APIs are moving targets, not frozen dependencies.

## Upstream references
- Source repository: https://github.com/can1357/oh-my-pi
- Session model: https://github.com/can1357/oh-my-pi/blob/main/docs/session.md
- Session statistics and audits: https://github.com/can1357/oh-my-pi/blob/main/scripts/session-stats/README.md
- Usage dashboard: https://github.com/can1357/oh-my-pi/blob/main/docs/user-facing-packages.md
- Hook types: https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/extensibility/hooks/types.ts

## Verified upstream capabilities (subject to installed version)
1. File sessions are generally persisted as project-bucketed JSONL under an OMP profile session root, with logical tree entries and parent IDs. Current versions may include a physical fixed-width title slot before the session header; older versions begin differently. Do not make naive line-one assumptions.
2. Histories can include fork/branch paths, nested subagent artifacts, externalized blobs, interrupted calls, and compactions. Reconstruct the **effective path** for each turn rather than treating log order as a single linear transcript.
3. `scripts/session-stats` supports incremental SQLite-derived analysis, token-cost audits, repeated reads, edit churn and compactions; `packages/stats` includes OMP usage dashboards/API and an importer.
4. `history.db` prompt history is separate from session transcript replay; it is optional context, not the source of tool sequences.
5. OMP exposes hooks for tool call/result and lifecycle events, with types subject to revision; some bridge or nested tool pathways may not be visible to a standard extension.
6. Profiles and XDG paths can shift roots. Do not hardcode ~/.omp paths if a resolver is available.

## M0 compatibility discovery checklist
- [ ] Record exact OMP binary path, version, source revision, package manager and config profiles.
- [ ] Inspect resolver for session, blob, stats and prompt-history roots; preserve profile boundaries.
- [ ] Inspect samples of current and older JSONL headers, malformed lines, title slot and linked blobs.
- [ ] Inspect branch/leaf replay, session migrations and subagent attribution.
- [ ] Reconcile exact tool-call ID/result matching, error flags, token/cost fields and missing clocks.
- [ ] Evaluate `session-stats`/`packages/stats` API availability, license, ownership and maintainability.
- [ ] Inspect installed extension API; determine hooks' blocking/async semantics and return types.
- [ ] Identify opaque shell/eval/bridge calls; record gaps rather than inferring total coverage.
- [ ] Test read-only concurrent analysis while OMP is writing and while sessions are rotated.
- [ ] Produce a versioned compatibility matrix and choose adapter strategy.

## Reuse decision template
| Component | Direct dependency? | Extract logic? | Data import? | Reimplement? | Reason/version/license |
|---|---|---|---|---|---|
| Session stats | pending | pending | pending | pending | audit in M0 |
| OMP stats dashboard | pending | pending | pending | pending | audit in M0 |
| Session parser | pending | pending | pending | pending | audit in M0 |
| Hooks | pending | pending | n/a | pending | audit in M0 |

Prefer **public supported APIs > read-only import of documented data > vendored compatible logic > new implementation**. Avoid importing internal upstream code solely because it exists; audit churn.

## Compatibility test matrix
- At least two known OMP schema/version fixture families; current installed and one legacy sample.
- Branch and subagent nested history; interrupted call; zero-call session.
- Compaction, blob reference, title-slot, aliased moved session and truncation.
- Multiple model/provider usage shapes and missing token-cost accounting.
- Fresh install, XDG profile and no-session state.

A version mismatch must fail **closed** for active interventions and remain explicit/diagnosable for passive reads.
