# 20 — Continual learning engine

RATCHET must accumulate tested behavioural improvements over time without turning hypotheses into unquestionable rules.

## Closed loop
1. **Observe** normalized source/session/tool facts with environment, lineage and privacy.
2. **Detect** deterministic inefficiencies with exclusions and explicit unknowns.
3. **Cluster** comparable independent events by error shape, tool/action, task class, project, model and environment.
4. **Diagnose** the likely failure mechanism, retaining contradictory examples and missing evidence.
5. **Propose** a narrowly scoped typed rule: eligible context -> preferred action -> fallback.
6. **Experiment** with proper baselines, preregistration, independent success criteria and resource accounting.
7. **Promote** only after quality/safety gates and exact rule-version approval.
8. **Monitor** live outcomes, drift, unintended effects and RATCHET's own overhead.
9. **Remember** verified lessons; suspend rules that become stale or incompatible.
10. **Share** optional privacy-scoped verified lessons to Mind, WEAVE and the OMP adapter.

## Pattern fingerprint
Combine normalized error class, tool/command shape (redacted), meaningful state changes, outcome, task purpose when evidenced, environment/tool availability, OMP version, model revision, project class and session branch. Do **not** merge unrelated failures based only on text similarity. Deduplicate cloned/replayed sessions and exclude model-generated analyses as independent evidence.

## Failure-to-recovery evidence
Observe what changed between a repeated error and the first successful attempt. That change suggests a remedy, **not causal proof**. Require independent validation across matching workloads.

## Root causes
Knowledge/documentation gap; stale file/cache context; incorrect navigation strategy; unsupported tool operation; blind retry; excessive context collection; ineffective task decomposition; avoidable serial execution; infrastructure/permissions; unresolved or mixed. Allow "unknown" rather than forcing a neat diagnosis.

## Negative learning
Preserve rejected hypotheses with evidence and environment scope so the analyser doesn't repeatedly rediscover failed "optimisations". Reopen when new independent evidence or a relevant version change appears. This is as important as retaining successful lessons.

## Applicability and conflicts
Before recommending/applying, verify immutable approval state, lease, eligible OMP/model/tool/project versions, current tool health, user and security instructions, confidence/coverage, canary budget and absence of conflicting rule. On doubt, fall back to advisory/shadow/baseline.

## Decay and revalidation
Keep last verified trial, sample coverage, dependencies and environment version. Suspend/retest when OMP, model, tool, language server or adapter changes; when tasks drift; when false positives increase; or after an evidence TTL. **Suspension is not deletion**.

## Token-aware delivery
Never load the entire learnt rulebook into every agent prompt. Emit a short recommendation only on matching eligibility. Measure context cost of the recommendation itself; require net benefit.

## Anti-feedback-loop invariant
Model diagnosis, repeated reports and duplicate records do not constitute new independent observations. Distinguish observed facts, inferred suspicion, hypothetical counterfactual, trial outcomes and human approvals in durable typed records.
