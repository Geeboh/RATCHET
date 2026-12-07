# RATCHET project state

**As of:** 2026-12-07  
**Phase:** bootstrap/specification  
**Implemented product functionality:** none  
**Authoritative repository:** https://github.com/Geeboh/RATCHET

## Status at creation
- [x] Product concept defined: a continual improvement engine for OMP **agent behaviour**, not source-code optimisation.
- [x] Initial architecture and roadmap specified.
- [x] First detector taxonomy, schemas, privacy model, dashboard, operations and prompts specified.
- [ ] M0: Installed OMP environment and upstream source compatibility audit.
- [ ] M1: Historical read-only importer and baseline.
- [ ] M2: Verified deterministic detectors and evidence.
- [ ] M3: Native LAN dashboard and reports.
- [ ] M4: Live read-only instrumentation.
- [ ] M5: Controlled experiment laboratory.
- [ ] M6: Controlled adaptive rule engine.
- [ ] M7: Ecosystem adapters.
- [ ] M8: Continuous evaluation and improvement governance.

## First action for OMP/Codex
Execute `prompts/OMP-KICKOFF.md`. Deliver M0's compatibility and reuse matrix, implement only the M1 thin vertical slice, and record exact command output for tests. Do not pretend documentation equals implementation.

## Open decisions
1. Runtime selection and packaging after OMP version/environment discovery (TypeScript/Bun candidate).
2. Exact maintained upstream stats reuse strategy; prefer library contract or read-only data interchange to vendoring.
3. User-approved historical source and retention scope; no default raw-history export.
4. Model judge selection and maximum token budget (model-free baseline is mandatory).
5. Native LAN authentication and TLS implementation, including reverse-proxy mode.
6. License choice by repository owner; do **not** import GPL/AGPL or other code without assessment.

## Canonical principle
An optimisation is promoted only when controlled evidence supports that it improves resource usage **and** preserves task quality. If uncertain, retain as advice, not an automatic policy.

Update the paired `bootstrap/status.json` after any milestone transition.
