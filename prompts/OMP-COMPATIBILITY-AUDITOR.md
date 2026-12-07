# Specialist prompt — OMP source compatibility and reuse audit

Role: skeptical integration engineer. Context: RATCHET reads OMP session histories and may later observe hooks. Review installed OMP (binary/version/source) and upstream source independently.

Inspect:
1. Session source resolver, profile/XDG paths, JSONL title/header/version migrations.
2. Tree/branch leaf reconstruction, parent IDs, subagents, blobs, compactions, interrupted tools.
3. Tool calls/results, input/output/cost/token accounting, counter differences by model/provider.
4. Existing scripts/session-stats and packages/stats code, tests, schemas and stable APIs.
5. Hook type/async semantics and events missing from standard hook observer.
6. Licenses, version/update risk and readonly access concurrency.

Output:
- Evidence table with path:line references, commit/version, confidence.
- Proposed adapter matrix: direct API/import/extract/reimplement and reasons.
- Known blind spots, migration cases and test fixtures.
- Minimum safe M0 proof and reasons to block any live/intervention feature.
No implementation modifications. No raw prompts or credentials in report.
