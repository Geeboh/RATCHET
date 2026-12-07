# 06 — Detector catalog and implementation contract

## General model
Every detector is a pure, versioned analyser of normalised events plus bounded contextual metadata. Output is a **finding**, not a proof of avoidable cost. Required fields: ID/version, applicability, trigger events, matching logic, context window, evidence references, severity, confidence, estimated waste bounds, false-positive exclusions, and tests. Detector runtime must obey memory/CPU limits and must never write to OMP history.

## Priority initial detectors
| ID | Priority | Signal / candidate inefficiency | False-positive safeguards |
|---|---|---|---|
| NAV-001 | M1 | Sequential bounded reads of same unchanged file before target section located | Exclude sequential chunking explicitly requested, large unsearchable formats, changed revision |
| NAV-002 | M2 | Re-read same byte range without intervening change or clear need | Account for resumed/branched context and validation after edits |
| NAV-003 | M2 | Repeated repo-wide search for same term | Verify source contents/index availability changed |
| NAV-004 | M2 | Broad file traversal where a known path/symbol was already available | Check user requested discovery/audit; visibility of path at decision time |
| NAV-005 | M2 | LSP symbol lookup missed despite known symbol and working LSP | Check symbol ambiguity, LSP health, file size and cost |
| NAV-006 | M2 | Repeated reading after exact result already provided by an earlier tool | Confirm same branch/context and not a necessary integrity check |
| EDIT-001 | M1 | Repeated edit/patch failure with identical anchor/arguments | Count tool/native error only; classify changed input separately |
| EDIT-002 | M2 | Fix-revert-fix oscillation on same region | Confirm intentional experiment/revert isn't a defect |
| EDIT-003 | M2 | Incompatible edit syntax or stale anchors repeatedly retried | Distinguish upstream tool parser changes and changed files |
| EDIT-004 | M2 | Edit succeeded but unneeded whole-file reread follows | Exclude compilation-sensitive or safety-required verification |
| CMD-001 | M1 | Exact failing command repeated with no relevant state change | Exclude transient network/process errors and expected polling |
| CMD-002 | M2 | Repeated unsupported flags/command forms | Version-scoped tool capabilities and intentional discovery |
| CMD-003 | M2 | Failure -> no diagnostic change -> same failure loop | Detect dependency/state change and test expected retries |
| CMD-004 | M2 | Expensive command run without bounded output/capture | Exclude tasks requiring full results; privacy classification |
| CONTEXT-001 | M2 | Tool result oversized relative to next usage | Context-residency ≠ direct billed tokens; preserve necessary data |
| CONTEXT-002 | M2 | Unnecessary repeated summary/recap before task continuation | Exclude real branch/compaction context recovery |
| CONTEXT-003 | M2 | Context compaction recurring soon after avoidable huge reads | Model window, compaction policy and intervening tasks |
| CONTEXT-004 | M2 | Verbose low-information diagnostics repeatedly pasted into context | Hidden actionable information and user-requested diagnostics |
| RESEARCH-001 | M2 | Re-retrieved same docs for unchanged version | Respect doc freshness, license, feature changes |
| RESEARCH-002 | M2 | LLM/human search invoked when local indexed source available | Index freshness, query mismatch and retrieval quality |
| FLOW-001 | M2 | Independent tasks unnecessarily serialized | Check resource dependency, lock contention, user request |
| FLOW-002 | M2 | Subagent spawned then repeats parent's already available context | Respect subagent context isolation and delegated task needs |
| FLOW-003 | M2 | Subagent work abandoned after startup/context cost | Classify legitimate cancelled/failed experiments |
| FLOW-004 | M2 | Plan/replanning loop without progress or new evidence | Intentional brainstorming/clarification and hidden user input |
| ERROR-001 | M2 | Repeated error class across sessions without successful strategy change | Separate distinct root causes and environment versions |
| ERROR-002 | M2 | Repeated user correction for a comparable behaviour | Avoid inferring user sentiment or correctness from tone alone |
| SAFETY-001 | M2 | Verification/approval skipped before a high-impact operation | No automatic intervention; only evidence-backed advisory |
| CACHE-001 | M2 | Identical expensive retrieval without valid reuse | Cache staleness and privacy scopes |
| REUSE-001 | M7 | Agent regenerates asset with verified reusable equivalent available | Require WEAVE provenance, compatibility and quality match |
| ENV-001 | M2 | Version/config mismatch rediscovered repeatedly | Version-scoped, confirm actual environment unchanged |
| LATENCY-001 | M4 | Tool/model wait time outlier with repeated ineffective polling | Distinguish remote outage, intentionally long jobs, clock gaps |
| MODEL-001 | M8 | Model-version-specific recurrent inefficiency | Require sufficient comparable samples and controlled covariates |

## M1 minimum set
Implement **NAV-001, EDIT-001 and CMD-001** as independent, deterministic detectors. Include known-negative examples, observed-data completeness warnings and evidence links. One detector may be a vertical slice first; M1 gate requires all three.

## Concrete NAV-001 detection
1. Group read operations by canonical session-effective path, resolved file identity/revision and target task window.
2. Recognize bounded slices increasing through a file (e.g. lines 1–200, 201–400, 801–900).
3. Look for independent evidence the agent sought a named symbol/feature and earlier reads did not contain it. Never infer hidden intention from file position alone.
4. If evidence is weak, label "potential navigation churn" rather than "wrong-file-position error".
5. Exclude explicit full-file review requests, inaccessible search tools, changed revisions and cases where sequential reading was needed for comprehension.
6. Estimate only **possibly** avoidable bytes/tool calls; never claim counterfactual savings until experimentally tested.
7. Recommend candidate NAV-001 `symbol-first-navigation` only when symbol is known and LSP available. Otherwise prefer bounded search.
8. Detect degeneration (e.g. LSP returns ambiguous or stale symbol) and force fallback.

## Concrete EDIT-001 detection
Use matching edit signature (file identity + operation kind + input hash + error class), time/task window and no relevant file revision. Two retries are a signal, not an automatic conclusion. Different patch anchors, legitimate backoff or changed workspace state do not count as repeated identical failure.

## Concrete CMD-001 detection
Canonicalize executable/arguments with secret stripping; associate with cwd/tool version/state hashes and outcome. Permit controlled retries with backoff, transient failures and watch/poll semantics; repeated deterministic errors with no state change are stronger evidence.

## Detector implementation interface (proposed)
~~~typescript
interface Detector {
  id: string;
  version: string;
  requiredEventKinds: string[];
  analyze(window: Readonly<NormalizedWindow>, ctx: Readonly<DetectorContext>): FindingCandidate[];
  explain(candidate: FindingCandidate): EvidenceSummary;
  fixtures: { positive: string[]; negative: string[] };
}
~~~
Provide a structured "insufficient evidence" state for missing context. Detector registry loads only schema-validated, trusted detectors; no dynamic untrusted user-supplied code.

## Feedback and calibration
- Owner can accept, reject, label expected work, flag false-positive, or defer.
- Suppressions scope to detector version + project/tool/model where necessary, with expiry/review.
- Separate rule precision/recall on labeled fixtures from real-world observed feedback rates.
- Each detector receives adversarial fixtures: changed file, fork branch, hidden file revision, tool alias, missing result, user-requested full-file read, legitimate retry, redacted content.
