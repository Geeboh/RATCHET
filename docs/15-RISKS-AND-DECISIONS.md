# 15 — Risks, architectural decisions and open questions

## Major risks and mitigations
| Risk | Impact | Control |
|---|---|---|
| Upstream OMP format/API churn | Parser/hook breakage | Versioned adapters, compatibility tests, safe passive fallback |
| Detector false positives | Bad advice and regression | Negatives, evidence levels, human feedback, canary, rollback |
| Optimiser overhead exceeds saved work | Negative ROI | Deterministic first, bounded inference, benchmark net benefit |
| Missing historical evidence | Incorrect attribution | Explicit coverage/unknown markers, no invented calls |
| Privacy leaks from prompts/output | Severe harm | Local first, redaction, no egress by default, auth |
| Reward hacking on token metric | Lower task quality | Quality and safety gates independently enforced |
| Correlated task samples | Overstated significance | Stratification and task-level trials, uncertainty estimates |
| Data retention/storage explosion | Resource pressure | Incremental cursors, derived metadata, configurable retention |
| Uncontrolled rule interactions | Surprising tool behaviour | Scope conflicts, rule precedence, expiry and global kill switch |
| Overcoupling to ecosystem projects | Fragile updates | Optional, versioned adapters and no mandatory dependencies |
| Unsafe updater | Supply chain compromise | Signed/verifiable releases, backups and tested rollback |
| License/version mismatch when reusing OMP internals | Legal/technical issues | M0 audit before vendoring/copying source |

## ADR-001: standalone first
**Decision:** local-first standalone service with optional OMP plugin. **Reason:** no forced OMP fork, independent lifecycle, optional integrations, usable offline. **Status:** accepted for planning.

## ADR-002: evidence before intervention
**Decision:** read-only historical analysis first; no automatic tool or prompt mutation until M6 verified and explicitly approved. **Status:** accepted.

## ADR-003: data minimisation
**Decision:** preserve originals in OMP-owned storage, keep RATCHET-derived index separate, redaction at display/egress, metadata default. **Status:** accepted.

## ADR-004: one global install with override cascade
**Decision:** host installation and global/profile/project settings, granular inherit/reset, onboarding and admin troubleshooting. **Status:** accepted.

## ADR-005: native authenticated LAN access
**Decision:** first-class LAN service, explicit bind and secure auth; no SSH tunnel dependency. **Status:** accepted.

## ADR-006: reuse upstream where viable
**Decision:** evaluate current stats/session parser and existing libraries before replacement; no vendor decision before license and API checks. **Status:** accepted.

## ADR-007: technology candidate
**Decision:** TS/Bun + SQLite candidate, **pending M0 proof**. Do not lock prematurely.

## Open questions for M0
- Exact installed OMP binary, versions and profile resolver?
- Supported tool/hook visibility gaps and how to measure missed events?
- Which OMP stats components support stable import vs direct reuse?
- How is successful task completion independently established for varied work?
- What are sensible minimum sample sizes and canary stopping margins by risk class?
- Should local redacted evidence cache use encryption by default on this deployment?
- Which dashboard auth strategy works best in the target LAN?
- What are permitted default scan schedule, retention and resource budgets?
- Who owns release signing, incident response and license decision?

Record every resolution as a dated ADR with alternatives, evidence, affected requirements and rollback path.

## Design anti-goals
Agent self-training on secrets; invisible prompt rewriting; automatic full-history export; a rigid one-size-fits-all "best" prompt; treating estimated token savings as money saved; replacing quality tests with LLM opinion.
