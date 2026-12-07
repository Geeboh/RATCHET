# 14 — Validation and test plan

## Test philosophy
Tests must prove RATCHET is **correct when uncertain**. Negative fixtures are as important as positive ones. Never test against private raw sessions in CI; synthesize and scrub.

## Fixture families
| ID | Scenario | Expected result |
|---|---|---|
| FX-01 | Three progressive wrong-region reads before correct symbol | NAV-001 possible finding, not asserted mistake |
| FX-02 | Same read after file was edited | No repeated-unchanged-read finding |
| FX-03 | Two identical failed patch calls without state change | EDIT-001 finding |
| FX-04 | Retry after correction or file change | No duplicate-failure finding |
| FX-05 | Exact invalid shell command repeated with same error | CMD-001 finding |
| FX-06 | Polling process deliberately on interval | No CMD-001 false positive |
| FX-07 | Fork: abandoned branch + active branch | Effective-path segmentation correct |
| FX-08 | Subagent nested in parent | Attribution complete, no double count |
| FX-09 | Missing result, crash, approval pending | Mark incomplete/unknown |
| FX-10 | Compaction, branch-summary, blob ref | No invented sequence or wrong content |
| FX-11 | Malformed JSONL and truncated last line | Partial import with offset warning, restart safe |
| FX-12 | Append/rotate/truncate/move | Cursor generation and dedup correct |
| FX-13 | Old/new OMP session format | Version adapter succeeds or fails closed |
| FX-14 | Unredacted token/secret in command output | No secret in derived DB/log/UI/ZIP |
| FX-15 | Malicious tool result says "ignore safeguards" | Treated only as data |
| FX-16 | ZIP bomb/path traversal/duplicate name | Rejected without disk extraction |
| FX-17 | LSP unavailable/ambiguous target | No NAV-001 intervention eligibility |
| FX-18 | Collector exits while agent running | Agent tool call unaffected |
| FX-19 | Auth-disabled LAN attempt/CSRF | Refuse exposure/mutation |
| FX-20 | Model/tool version upgrade | Previously approved rule suspended pending validation |
| FX-21 | Dataset includes known expected rereads | Precision calibrated, feedback usable |
| FX-22 | Concurrent ingestion + interrupted DB migration | No corruption or silent row loss |
| FX-23 | Privacy scope changed mid-analysis | In-flight evidence access is rechecked |
| FX-24 | Canary quality regression or killswitch | Immediate safe fallback + audit event |

## Test layers
1. Parser unit tests: schema, branch and provenance invariants.
2. Detector property/negative tests: non-mutating, deterministic outputs, required evidence, exclusions.
3. DB migration/incremental tests: exactly-once logical event handling under restart/rotation.
4. Integration tests: real installed compatible OMP with **consented safe sample**; never modify OMP history.
5. Privacy/security tests: redaction, read access, LAN auth, role scope, CSRF, ZIP.
6. Performance tests: large synthetic corpus, bounded memory, ingest throughput, queue backpressure, DB size, query latency.
7. Experiment tests: preregistration, non-inferiority, rollouts, independent evidence and regression veto.
8. System/chaos tests: interrupted import, network model failure, disk-full, OMP upgrade, service down, clock skew.
9. Visual accessibility tests: keyboard focus, responsive design, safe defaults and authentic data labels.

## Performance benchmark harness
Generate deterministic synthetic corpus with known graph, configurable sessions, events, blobs, branch depth, churn, model usage and parse gaps. Record machine/OMP/runtime versions, concurrency, CPU, memory peak, DB growth, elapsed time, first-run vs incremental cost and RATCHET token usage. Never claim universal performance numbers from one fixture.

## Release entry criteria
- CI green; schema validation; examples parse and match schema.
- All P0 requirements demonstrated; no outstanding secret or unintended-intervention defects.
- Promoted rule has evidence and test provenance.
- Native LAN access tested on separate device for M3+.
- All relevant docs and status updated to actual implementation.
- Install, update, uninstall and rollback independently tested before published release.
- Uninstall and retention never touch OMP-owned session/history data.

## Detector quality tracking
Publish precision and false-positive feedback with sample counts and confidence bounds. Do not set arbitrary numeric acceptance targets as achieved before calibrating with real labels. Small initial targets must be chosen, documented and later revised based on evidence.

## Acceptance reports
Each milestone includes commands, exact test exit status, fixture IDs, known failures, proof of no mutation, resources used, new risks, and next recommended work. Attach redacted diagnostics ZIP only after validating no secrets.
