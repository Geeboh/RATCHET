# 07 — Metrics, scoring and evidence standards

## North-star measure
**Quality-preserving net work reduction per comparable completed task.**

Avoid simply optimizing average tokens per session: a "cheap" failed session may cost more after correction, and task difficulty varies.

## Levels of evidence
E0 — anomaly heuristic; incomplete or ambiguous.
E1 — reproducible detector finding with source/call references.
E2 — repeated pattern in sufficiently comparable observations with falsifiable explanation.
E3 — retrospective simulation or estimated counterfactual; **not causal proof**.
E4 — controlled prospective trial showing quality non-inferiority and material resource benefit.
E5 — sustained production canary confirming effectiveness across relevant changes.

Only E4/E5 evidence permits consequential automatic promotion, plus separate approval/safety controls.

## Core metrics (record denominator, segment and coverage)
- **Success:** task complete per explicit test or acceptance; pass/fail/unknown. Do not equate agent's self-report with success.
- **First-pass success:** correct outcome without relevant rework and with verification.
- **Cost:** actual provider-reported input, output, cache-read/cache-write usage; billed cost only when actually available. Subscription cost is not API invoice equivalence.
- **Tool overhead:** tool count, latency, error count, error class, bytes/tokens of args/results.
- **Time:** active wall time, monotonic duration where observed, queue/wait vs execution; bound missing clocks.
- **Rework:** identifiable repeated file reads, retries, reverted edits, duplicate research with revision awareness.
- **Intervention:** human correction count, approvals, manual recovery effort where observable.
- **Agent cost:** RATCHET import/compute/disk/model/network cost, including analysis itself.
- **Coverage:** percent sessions/events parseable, missed hook calls, redaction loss, blind spots.
- **Safety:** privacy exposures, unexpected tool interventions, blocked legitimate actions, rollback failures.
- **Rule health:** eligible decisions, applied decisions, disagreements, false-positive feedback, regressions.

## Resource accounting
Observed gross delta = baseline attributable resources − treatment attributable resources.
Observed **net** delta = gross delta − RATCHET instrumentation/analysis/deployment overhead allocated to that workload.
When token types have different prices, use provider-specific cost weights; never mix token totals and dollars silently.
"Context-residency tokens" (result length × subsequent requests) is a **heuristic exposure metric**, not independently billed usage. Any estimated "tokens avoided" must be labeled simulation until measured in trials.

## Suggested finding priority — not a proof of savings
~~~text
priority_score =
  confidence_calibrated ×
  frequency_adjusted ×
  bounded_impact ×
  (1 − safety_risk_fraction) ×
  evidence_coverage

Apply capped/normalized factors; retain each original component.
~~~
RATCHET must not use a single opaque score to promote a rule; promotion requires independent gates.

## Trial analysis
- Pre-register target population, eligibility, controls, quality non-inferiority margin, minimum effect size and stopping criteria.
- Stratify by task type/complexity, OMP version, model, project, language, tool availability and hardware.
- Keep failures and abandoned tasks in the denominator.
- Use matched or randomized assignments where feasible; do not compare easiest treatment tasks against hardest historical controls.
- Use uncertainty intervals (prefer cluster-robust/bootstrap by task/session where dependent) and report sample counts/missingness.
- Guard against sequential-peeking false discovery; revise before running further exploratory tests.
- Assess tail latency and catastrophic failures, not just mean cost.
- Require negative control tests where detector candidate should not alter decisions.

## Quality gate examples
Candidate improvement cannot pass if it causes a known correctness regression, unauthorised access, privacy leak, increased catastrophic failure, reduced required validation or unacceptable user interventions. If quality measurement is insufficient, remain advisory regardless of apparent token savings.

## Observation -> recommendation lifecycle
1. Detector emits observation and coverage.
2. Cluster aggregates independent comparable events.
3. Analyst proposes falsifiable hypothesis and alternatives.
4. Lab tests measured outcome; cost includes RATCHET overhead.
5. Owner reviews and sets rollout limits.
6. Canary monitors success/latency/cost/safety; revert on harm.
7. Retest after relevant OMP/tool/model version change.

## Model fingerprints
Represent as distribution by model revision + runtime + toolset + project class; compare against matched workloads. Profiles are behaviour summaries, not psychological characteristics of an agent. Apply minimum sample thresholds and privacy rules.
