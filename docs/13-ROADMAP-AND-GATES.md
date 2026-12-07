# 13 — Roadmap, work breakdown and strict milestone gates

**As of initial bootstrap: no implementation milestones are complete.** Documentation is groundwork, not product delivery. Each milestone has an end-to-end demonstration, test report, performance/quality evidence, docs/state update and rollback plan.

## Dependency graph
~~~mermaid
flowchart LR
  M0["M0 Verify"] --> M1["M1 History"]
  M1 --> M2["M2 Detectors"]
  M2 --> M3["M3 Dashboard"]
  M2 --> M4["M4 Live observer"]
  M2 --> M5["M5 Lab"]
  M4 --> M6["M6 Behaviour"]
  M5 --> M6
  M3 --> M7["M7 Integrations"]
  M6 --> M8["M8 Continuous"]
  M7 --> M8
~~~

## M0 — Compatibility, reuse and project skeleton
**Deliver:** installed OMP source/version survey, session schema/version fixture matrix, stats reuse decision, threat model confirmation, chosen stack, command/package skeleton, test harness, structured logger, synthetic fixture set.
- T0-S1 Inspect installed OMP paths, profiles and session graph.
- T0-S2 Audit upstream stats, hooks, source license and compatibility.
- T0-S3 Choose architecture and record ADRs; confirm user/non-root service model.
- T0-S4 Configure CI test/static/schema/docs checks.
**Gate G0:** evidence-backed compatibility report, passing synthetic parser spike, no write to OMP source/history and reproducible setup.

## M1 — Historical read-only ingestion and baseline
**Deliver:** session-source discovery, append-safe incremental import, provenance, core usage accounting, NAV-001 / EDIT-001 / CMD-001, CLI report, coverage and cost-of-collector metrics.
- T1-S1 Discover and permission-check sources.
- T1-S2 Parse versioned session/event trees, forks, subagents and missing events.
- T1-S3 Build dedicated SQLite index and migration framework; idempotency.
- T1-S4 Implement three initial detectors with negative fixtures.
- T1-S5 Baseline report, redacted evidence links, diagnostics.
**Gate G1:** verified positive/negative detector fixtures; all indexed data reproducible; no original mutation; restart/resume/rotate tests; zero-model mode and coverage report.

## M2 — Behavioural pattern intelligence
**Deliver:** detector registry, 20+ detectors, model/environment stratification, clustering, human labels, suppression rules, bounded optional LLM analyst, confidence and false-positive measurement.
**Gate G2:** each detector has evidence/exclusions/fixtures; sample-gated patterns; model costs metered; no LLM proposal auto-applied.

## M3 — Operational LAN dashboard
**Deliver:** first-run onboarding, authenticated native LAN UI, scopes/filters/drill-down, project/global settings with inheritance and reset, timeline/treemap/heatmap, diagnostics, import progress and feedback.
**Gate G3:** separate LAN device connects without SSH, auth/CSRF/security tests, no secret leaks, accessible workflow and useful loading/empty states.

## M4 — Live passive observer
**Deliver:** optional OMP event hook adapter, queue/backpressure/missing-coverage counters, observer health, parent/subagent trace linking, minimal CPU/memory overhead.
**Gate G4:** observer outage does not delay/block OMP; no input mutation; load and failure tests; opt-in enable/disable.

## M5 — Optimisation laboratory
**Deliver:** hypotheses, preregistered experiments, frozen task fixtures, prospective matched/randomised trials, quality gates, budget enforcement and explanation of counterfactual limits.
**Gate G5:** simulated vs measured savings clearly distinguished; reproducible experiment; quality non-inferiority and cost accounting; explicit negative controls.

## M6 — Controlled adaptive rules
**Deliver:** immutable versioned rules, advisory/shadow/approval/canary/stable states, per-scope configuration, conflict resolution, rollout caps, rollback, global kill switch.
**Gate G6:** only approved validated eligible interventions; forced adapter crash, incompatible schema and regression trigger safe fallback; audit proof.

## M7 — Ecosystem integration
**Deliver:** optional discovery/manifest/API adapters for Mind, WEAVE, CANOPY, Embercache, Tersio and semantic LSP; share only verified and privacy-scoped results.
**Gate G7:** RATCHET works fully with all integrations disabled; version mismatches are safe/clear; no duplicate accounting.

## M8 — Continual improvement governance
**Deliver:** regular re-evaluation, drift/change-point detection, adaptive but bounded scheduling, behavioural fingerprints, rule expiry/revalidation, report upkeep, monitoring of optimiser ROI.
**Gate G8:** demonstrated improvement under approved trials, no observed quality/security regression, credible uncertainty, automatic suspension on drift, sustainable resource budget.

## Release strategy
- **0.1.0**: M0/M1 read-only developer preview.
- **0.2.0**: M2 detector engine and calibration.
- **0.3.0**: M3 native LAN dashboard.
- **0.4.0**: M4 live observer + M5 lab preview.
- **0.5.0**: M6 limited explicitly approved interventions.
- **0.6.0**: M7 optional integrations.
- **1.0.0**: M8 governance and full production release gates.
Versions are tentative roadmap labels, not published releases.

## Progress rules
Maintain `PROJECT_STATE.md` and `bootstrap/status.json`; record actual commit/test/output evidence, blocked prerequisites, next task, estimates labelled as estimates. Avoid "M8 done" claims simply because a plan or dashboard mockup exists. Use T*-S* IDs in issue tracker and CANOPY/WBS adapter if present.

## Immediate kickoff sequence
M0 audit -> synthetic fixtures -> M1 one-detector vertical slice -> complete M1 gates -> M2. Do **not** build self-changing prompts, auto-remediation or broad UI before trustworthy evidence ingestion.
