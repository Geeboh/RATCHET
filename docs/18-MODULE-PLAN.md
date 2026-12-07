# 18 — Proposed implementation skeleton and component contracts

**Provisional until M0 compatibility proof.** The following is a concrete starting structure for Codex/OMP. Do not generate a nonfunctional flood of stubs; implement one complete thin slice at a time.

~~~text
ratchet/
  packages/
    core/                 # immutable events, evidence, detector engine, scoring, rule types
    omp-adapter/          # installed-version detection, session parser, hook observer
    db/                   # SQLite migrations, cursors, index queries
    detectors/            # NAV, EDIT, CMD, CONTEXT, FLOW, ... pure analyses
    cli/                  # ratchet doctor/scan/report/config
    service/              # scheduler, API, role-bound auth, budget enforcement
    dashboard/            # native LAN client; no backend assumptions before M3
    lab/                  # experiments, task fixtures, outcome measurement
    rule-engine/          # versioned state machine and killswitch; after M6
    integration-sdk/      # versioned opt-in consumer/export contracts
    diagnostics/          # JSONL logs, metric snapshots, ZIP self-analysis
  tests/
    fixtures/synthetic/   # always include positive + negative cases
    parser/
    detectors/
    security/
    migrations/
    performance/
    integration/
  scripts/                # reproducible dev setup and release tooling when implemented
  docs/ prompts/ contracts/ examples/ bootstrap/
~~~

## Example interface boundaries
~~~typescript
type Confidence = "unknown" | "low" | "medium" | "high";
type Coverage = {
  parsed: number;
  skipped: number;
  opaque: number;
  missingToolResults: number;
};
interface SourceAdapter {
  readonly id: string;
  probe(root: string): Promise<CompatibilityReport>;
  stream(cursor?: SourceCursor): AsyncIterable<NormalizedEvent>;
}
interface Detector {
  readonly id: string;
  readonly version: string;
  evaluate(window: Readonly<EventWindow>): FindingCandidate[];
}
interface EvidenceStore {
  writeDerivedEvent(e: NormalizedEvent): Promise<void>;
  queryRefs(filter: EvidenceFilter): AsyncIterable<EvidenceReference>;
}
interface RuleGate {
  eligible(rule: ImmutableRuleVersion, context: DecisionContext): EligibilityResult;
  authorize(action: ProposedAction, evidence: TrialEvidence): ApprovalResult;
}
~~~

These are illustrative signatures, not a settled public API. Normalize with JSON Schema and test compatibility across packages.

## First end-to-end vertical slice
A single fixture with 4 read calls and an explicit target hint:
1. Source adapter reads JSONL safely and identifies entry lineage.
2. DB imports normalized bounded metadata under transaction.
3. NAV-001 emits an E1 **possible** navigation-churn finding with 3 evidence refs.
4. CLI prints a redacted report and "estimated, not proven" label.
5. Re-run source unchanged: no duplicate events/findings.
6. Rewrite file/revision and re-run: detector declines or recalculates appropriately.
7. Collect diagnostics ZIP containing only derived, redacted information; analyse in memory once diagnostics module exists.
8. Confirm original source SHA remains identical and no network called.

## Parser implementation notes
- Read streaming text, byte offsets, line boundaries; avoid UTF-8 multi-byte split errors.
- Treat physical title slot and logical session header separately.
- Tolerate unsupported/old fields and unsupported content without fake parsing.
- Preserve actual parentId tree and differentiate wall-clock from agent traversal order.
- Resolve and attribute subagent scope without merging budgets incorrectly.
- Keep raw content path references permission-scoped, not eagerly copied.
- Shared state across integration versions must migrate with schema version.

## Deployment sketch
CLI and daemon share core library; daemon owns DB writer, API/auth and scheduled scanner. OMP plugin is a thin optional client; observer uses short bounded nonblocking queues and can work with daemon absent. No OMP core patch. LAN dashboard served by daemon or authenticated dedicated service; exact packaging validated in M0/M3.

## Definition of done for a module
- Clear stable interface, tests incl. negative case, structured diagnostics, resource bounds, no raw-secret leaks, version compatibility, docs and state updated.
