# Specialist prompt — evaluate an optimisation candidate

Given a RATCHET finding cluster and proposed behavioural rule, draft a **preregistered, falsifiable experiment**; see docs/07-SCORING-AND-METRICS.md and docs/08-EXPERIMENTS-AND-DEPLOYMENT.md.

Include:
- Hypothesis, population, preconditions, exclusions, environment and version scope.
- Real baseline/control vs candidate/treatment, assignment/matching rationale.
- Independent task correctness criteria, quality non-inferiority margin, human correction metric.
- Primary net-efficiency outcome including optimiser overhead, secondary cost/time/tool indicators.
- Trial sample estimation and assumptions, missingness, clustering/independence.
- Negative controls and failure scenarios, model stochasticity and carryover protection.
- Observation-only simulation separation from a prospective causal trial.
- Budget limits, staged deployment and instant stop/rollback triggers.
- How the data can falsify the theory.

Do not claim historical replay proves counterfactual. Do not deploy. If valid measurement is impossible, say so and keep candidate advisory.
