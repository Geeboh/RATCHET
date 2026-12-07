# 05 — Normalised events, provenance and storage contract

Treat these as **portable interface proposals**. Implementations may enrich them internally; version schema and migrations.

## Canonical identity
- `source_id`: random stable ID for an explicit root; not a leaked home path.
- `source_revision`: monotonically increasing generation after rewrite/truncate/rotate.
- `session_id`: upstream session ID when present; namespaced with source identity.
- `entry_id`, `parent_entry_id`: tree linkage; unknown permitted.
- `tool_call_id`: upstream call ID where available; for missing ID use a synthetic **marked** one tied to stable evidence, never imply upstream certainty.
- `event_id`: stable hash over source revision + byte offset + entry index + payload digest.
- `trace_id`: shared correlation for subagent/parent operation where proven; `confidence` when inferred.
- `schema_version`: explicit portable payload version.
- `detector_id` + `detector_version` for findings and reclassification.
- `evidence_ref`: internal safe token with underlying source/hash/span, redacted on export.

## Event kinds
session.open, session.branch, session.end, agent.turn, tool.start, tool.end, model.usage, source.version, source.gap, context.compact, user.intervention, detector.finding, analyst.hypothesis, experiment.measurement, rule.proposed, rule.promoted, rule.reverted, diagnostic.error. Prefer strict known kinds plus extensible opaque metadata.

## Required event envelope
~~~json
{
  "schema_version": "1.0.0",
  "event_id": "ev_sample001",
  "kind": "tool.end",
  "observed_at": "2026-12-07T01:00:00Z",
  "source": {"id":"source_local_demo","revision":1,"offset":1024,"hash":"sha256:example"},
  "session": {"id":"sess_demo","entry_id":"node-4","parent_entry_id":"node-3","branch_id":"branch-main"},
  "tool": {"call_id":"tc-17","name":"read","status":"ok"},
  "environment": {"omp_version":"unknown","model_id":"unknown","project_id":"demo"},
  "privacy": {"classification":"sensitive","redaction":"references-only"}
}
~~~

All timestamps must specify clock type and source (recorded wall-time, ingestion time or monotonic duration); don't claim precise latency from unordered/missing clocks. Keep content access separate from indexes.

## Finding lifecycle
`new -> triaged -> corroborated -> candidate -> experiment -> approved/rejected -> monitored -> resolved/reopened`. A finding may be marked false-positive or excluded without deleting original detector history. Pattern clusters carry number of **independent** instances and denominator, not just total matching raw calls.

## Finding evidence packet
- Event/source references and short redacted excerpts with explicit token/byte budget.
- Precondition checklist, exclusions considered, unknown evidence, and counterexamples.
- Observed result vs *estimated* avoidable waste in distinct fields.
- Context features (model, tool, project, language, file type, OMP version, file revision).
- Detector version, calibration/false-positive rate on test corpus, human dispositions.

## Data retention
Separate raw-read adapter access from persisted derived metadata, optional encrypted diagnostic artifacts and opt-in model-analysis snippets. Per-source access policy: `off` / `metadata` / `redacted-evidence` / `local-full-access`. Expiration applies to generated derived records and attachments; avoid deleting upstream OMP-owned data.

## Example types
See `contracts/event.schema.json`, `contracts/finding.schema.json`, `contracts/rule.schema.json` and `contracts/experiment.schema.json`. Schemas are proposals and must be validated against fixtures before acceptance.

## Hard cases
- A repeated file read after a write is often essential: include file revision/time evidence.
- A search can return stale/ambiguous positions: require source identity, scope and revision.
- A branch may include events never visible to the final effective context.
- Unfinished calls, interrupted sessions and subagent work are **unknown** until resolved.
- A tool result with no matched call is incomplete evidence, not proof of failure.
- Cross-project patterns are hypotheses until environment differences are controlled.
- Redaction can destroy analytical signal: record missingness/confidence; never bypass privacy to recover it.
