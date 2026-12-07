# 02 — Requirements and priority

**Priorities:** P0 = release-blocking foundation; P1 = first useful release; P2 = later capability. Milestones in `13-ROADMAP-AND-GATES.md` govern sequencing.

| ID | Priority | Requirement | Acceptance shorthand |
|---|---|---|---|
| FR-01 | P0 | Discover all **accessible retained** OMP session roots and supported profiles | Report included/excluded/missing sources and parser versions |
| FR-02 | P0 | Incremental, restart-safe JSONL ingestion | Append/rotate/truncate/reparse tests pass |
| FR-03 | P0 | Preserve session branch, fork, subagent and tool-call relationships | Fixture graph matches expected effective paths |
| FR-04 | P0 | Track evidence provenance and uncertainty | Every finding includes trace references |
| FR-05 | P0 | Default fully passive, no mutation | Filesystem diff and no-network test |
| FR-06 | P0 | Deterministic basic detectors, zero-model mode | Synthetic corpus produces known positives/negatives |
| FR-07 | P0 | Budget and attribute RATCHET overhead | CPU/memory/disk/tokens/latency visible |
| FR-08 | P0 | Redaction, local storage, source-level access controls | Secret fixtures do not leak to UI/export/log |
| FR-09 | P1 | Cross-session pattern clustering and deduplication | Stable fingerprints and evidence count |
| FR-10 | P1 | Rule-specific context eligibility and false-positive guards | Non-applicable cases never activate |
| FR-11 | P1 | Quality-aware baseline measurements | Observable vs inferred costs separated |
| FR-12 | P1 | Native authenticated LAN dashboard | Explicit bind + auth; no port forwarding |
| FR-13 | P1 | CLI doctor, import, scan, report and diagnostics | Works offline with actionable logs |
| FR-14 | P1 | User feedback and marking false positives | Auditable suppression and revision |
| FR-15 | P1 | Versioned detector/rule registry with history | Upgrade/downgrade without lost provenance |
| FR-16 | P1 | Optional live observer and bounded event buffer | No blocking OMP on collector outage |
| FR-17 | P1 | Experiment planning, controls and outcome validation | Reproducible, preregistered trials |
| FR-18 | P1 | Advisory and shadow rules | No tool mutation from shadow-only rule |
| FR-19 | P2 | Approved limited interventions and automatic kill-switch | Canary/regression/rollback tests |
| FR-20 | P2 | Optional adapters for WEAVE/Mind/Embercache/Tersio/CANOPY | Versioned opt-in contracts |
| FR-21 | P2 | Model/tool/environment behavioural fingerprints | Supports stratified comparisons |
| FR-22 | P2 | Differential analysis after OMP/model/runtime upgrade | Separates change point from drift |
| FR-23 | P2 | Controlled experiment scheduling and monitoring | Fair baseline and stop conditions |
| FR-24 | P2 | Portable privacy-safe exports | Machine + human readable, redacted |
| FR-25 | P1 | Global config with profile/project overrides, granular inherit/reset | UI and CLI show resolved source |
| FR-26 | P1 | Diagnostic ZIP self-analysis without extraction to disk | Detect failures and compare runs |
| FR-27 | P1 | Clean installation/update/uninstall and on-boarding | Idempotent, auditable, reversible |

## Quality attributes
- **Correctness:** malformed/unknown entries are quarantined with offsets, not silently discarded; no invented missing events.
- **Performance:** streaming bounded memory; cursor/mtime/size/hash based incremental import, benchmark on large corpora. Targets are verified in M0/M1, not fabricated.
- **Reliability:** agent continues normally if RATCHET crashes; collector cannot deadlock or stall critical hooks.
- **Security:** no open unauthenticated LAN endpoint; CSRF protection, least-privilege, no arbitrary command execution from browser.
- **Privacy:** original transcripts remain in place; project filters must not grant wider data access than owner.
- **Maintainability:** adapters versioned; schema migrations tested; no mandatory proprietary services.
- **Observability:** startup/configuration/stages/throughput/stalls/error/shutdown logs and correlation IDs.
- **Accessibility:** keyboard-operable UI, good contrast, reduced-motion support and accessible tooltips.
- **Install experience:** single global install, future scripts verified and checksum/version-pinned, dashboard usable over LAN.

## Data completeness contract
Each report declares: indexed sessions, skipped sessions, malformed lines, missing tool results, out-of-scope storage, available usage accounting, parser coverage, clock uncertainty and lineage coverage. "Entire history" always means *the full retained and accessible set*, never lost/unrecorded events.

## Out of scope for initial releases
Autonomous prompt rewriting, arbitrary shell remediation, modifying source repos, training model weights, uploading raw user histories, monitoring unrelated apps, real-time behavioural blocking before M6, multi-tenant hosting and guaranteed inference about unseen actions.
