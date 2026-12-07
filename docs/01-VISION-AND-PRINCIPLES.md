# 01 — Vision, scope and foundational principles

## Elevator pitch
Coding agents repeatedly waste work by navigating to the wrong region of a file, re-reading unchanged context, guessing commands, looping on failed edits, misusing available tools, gathering the same documentation and reacting ineffectively to errors. RATCHET makes repeated mistakes visible, learns **why** they occur, tests better strategies and distributes only verified improvements.

## What RATCHET is
A continuous improvement **control plane for agent process**, consisting of read-only history indexing, live passive observation, deterministic detectors, carefully budgeted diagnostic reasoning, experiments, governance and a LAN operations dashboard.

## What it is not
- A code linter, auto-refactorer, generic prompt manager, replacement agent runtime, universal model benchmark or surveillance product.
- An unrestricted self-modifying program.
- A guarantee that every session can be reconstructed; retained evidence has gaps.
- A requirement that all work pass through RATCHET to operate.

## Example outcome
History shows repeated wrong-offset reads for named symbols. A candidate advises symbol lookup first **when LSP is working and symbol identity is known**, with text-search fallback. Offline traces suggest potential savings but cannot prove it; a canary comparison shows equal success and lower attributable tool/context cost. Rule NAV-001 is promoted only for eligible environments. Regressions disable it.

## Foundational principles
P01. **Measured improvement**: no promotion without quality and cost evidence.
P02. **Never bash the same wall twice**: aggregate repeated errors and preserve lessons.
P03. **Agent behaviour, not code output**: analyse how the task is performed.
P04. **Ground every finding**: cite concrete calls, outcomes, offsets and environment.
P05. **Correlation is not causation**: counterfactuals are estimates pending controlled tests.
P06. **Right tool, right context**: learn context-sensitive choices, not blanket rules.
P07. **Determinism before LLMs**: rules and statistics first; selective AI only where useful.
P08. **Token frugality**: cost of learning must not eclipse savings.
P09. **Do no harm**: safety, correctness and user autonomy outrank efficiency.
P10. **Read-only first**: passive evidence collection precedes intervention.
P11. **Progressive authority**: advisory -> shadow -> approval -> canary -> auto only when approved.
P12. **Explainability and rollback**: no opaque permanent behavioural change.
P13. **Local-first and private**: histories may include secrets; minimal exposure.
P14. **Version-aware compatibility**: adapter contracts change with OMP/model/tool versions.
P15. **Reproducible evidence**: preserve stable source references, detector/build versions and experiment definitions.
P16. **Graceful degradation**: works without external model, optional project integrations or live hooks.
P17. **Scoped learning**: global vs model vs repository vs environment evidence must not be conflated.
P18. **Lifecycle hygiene**: installation, onboarding, updates, uninstall and data retention must be predictable.
P19. **Human-visible progress**: every rule and milestone has measurable, inspectable status.
P20. **Reuse where appropriate**: inspect OMP stats and existing ecosystem before replicating anything.

## Key outcomes
- Reduce unnecessary attempts/cost for equivalent completed work.
- Reduce repeated user corrections and wasted time.
- Surface recurring model-/project-/tool-specific failure modes.
- Build an inspectable, versioned library of **tested** practices, not folklore.
- Help identify regressions introduced by model/runtime/tool upgrades.

## Anti-metrics
Do not optimise raw tool calls alone, raw token count alone, number of detected "mistakes", number of automatically applied rules, or inferred dollars on subscription plans. All can mislead.
