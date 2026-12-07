# 08 — Experimentation, behavioural rules and safe deployment

## The core distinction
Historical evidence can establish **what happened**. Simulation may indicate **what could have happened**. A controlled prospective comparison is needed to assess **what actually changes** when a behavioural strategy is applied.

## Candidate-to-rule lifecycle
~~~mermaid
stateDiagram-v2
  [*] --> proposed
  proposed --> rejected
  proposed --> advisory
  advisory --> shadow
  shadow --> approved: evidence + explicit approval
  approved --> canary
  canary --> stable: passed quality + resource gates
  canary --> rolled_back: regression / operator action
  stable --> rolled_back: new regression
  stable --> suspended: model/tool version incompatible
  suspended --> shadow: revalidate
  rolled_back --> proposed: revised version
~~~

## Authority levels
- **off:** preserve rule metadata, no effect.
- **advisory:** display a suggestion or optional compact context if explicitly requested; no tool manipulation.
- **shadow:** evaluate eligibility and log hypothetical action; never change actual tool execution.
- **approval:** operator reviews scoped activation and exact effects.
- **canary:** bounded population/environment; runtime killswitch and quality monitors mandatory.
- **stable:** only rule actions already validated and authorised, constrained to eligibility and permissions.
- **suspended/rolled_back:** no intervention; audit reason retained.

## Proposed rule structure
Required: ID/version, lifecycle state, author/owner, creation time, intent, applicability predicate, preferred action, safe fallback, forbidden actions, model/tool/project/version scoping, evidence references, experiment IDs, quality gates, duration, rollout percent, approval ID, expiry, metrics, rollback threshold, dependencies and signature/trust metadata.

Rule IDs are stable; changes produce new immutable versions. No silent global update of active rules.

## Experiment plan
~~~yaml
experiment_id: EXP-NAV-001
hypothesis: "Symbol lookup reduces avoidable navigation reads without reducing success."
population:
  symbol_known: true
  lsp_healthy: true
  source_revision_known: true
arms:
  control: current_strategy
  treatment: symbol_first_with_text_search_fallback
assignment: task_level_randomized_when_feasible
primary_metric: quality_preserving_net_tokens_per_successful_task
quality_gate: no_known_correctness_regression
secondary_metrics:
  - tool_calls_per_completed_task
  - p95_wall_time
  - human_corrections
stop:
  security_incident: immediate
  correctness_regression: immediate
  budget_exceeded: immediate
  sample_floor: "decide during preregistration"
status: proposed
~~~

## Stages of validation
1. Pure detector fixtures incl. negatives.
2. Shadow evaluation on existing evidence (never claim causality).
3. Isolated controlled task fixtures using frozen source snapshots.
4. Randomized or well-matched prospective tasks, with equal tool/model permissions and human confirmation of task quality.
5. Canary deployment with explicit opt-in, bounded duration, metrics and kill-switch.
6. Full rollout only after stated evidence criteria; revisit on environment change.

## Replay limitations
Replaying historical prompt/tool transcripts does **not** prove what a stochastic model would do under alternative tool use. A "replay" can be used for deterministic parser/detector tests, or as a frozen task fixture with independently verified success. Label simulation vs live controlled test prominently.

## Rollback and kill switch
Every active intervention must atomically return to baseline on kill-switch activation, config mismatch, adapter failure, safety breach, rule conflict or monitoring loss. Persistent audit logs record who approved which version, evidence, exposure and rollback. No intervention may outlive its lease/expiry without revalidation.

## Conflict resolution
Safety policy > explicit user instruction > environment compatibility > verified rule priority > local project override > global default. Conflicting eligible rules fail to advisory/shadow with visible explanation; never silently chain incompatible tool rewrites.

## LLM analyst policy
Opt-in, bounded input/output tokens, explicit allowed model/provider, budget per run and per period, redacted evidence only, no raw archive export. Treat generated hypotheses as untrusted. The model may **propose**, never directly approve or deploy.

## Adaptive learning guard
An auto-learning system must not use its own generated "evidence" as independent corroboration. Separate detector validation data, original evidence, controlled experiment outcome and model diagnosis. Use immutable audit trails and adversarial validation to prevent feedback loops.
