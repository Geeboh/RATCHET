# 00 — Start here

RATCHET's primary job is to learn from OMP's **operating behaviour**: tool selection, reading/searching, editing retries, resource consumption, context handling, task splitting, safety checks and failure recovery.

## How to use this pack
1. Read `AGENTS.md` and `PROJECT_STATE.md`.
2. Read `01-VISION-AND-PRINCIPLES.md`, `02-REQUIREMENTS.md` and `03-ARCHITECTURE.md`.
3. Examine `04-OMP-COMPATIBILITY.md` **before** implementing a parser or plugin. Upstream moves fast.
4. Use `05-EVENTS-AND-DATA.md` and `contracts/` as provisional schema contracts.
5. Build detectors from `06-DETECTOR-CATALOG.md`; evaluate using `07-SCORING-AND-METRICS.md`.
6. Consult ``08–12` for promotion, UI, security, operations and integrations.
7. Advance via gates in `13-ROADMAP-AND-GATES.md` and tests in `14-TEST-PLAN.md`.
8. Start a coding agent with `prompts/OMP-KICKOFF.md`, not an unrestricted "build everything" instruction.

## Decisions already made
- Name **RATCHET**, tagline **Stop repeating the mistake. Keep the improvement.**
- Standalone service and optional OMP adapter; integrations never mandatory.
- Local-first read-only historical scans precede live interception.
- Native authenticated LAN dashboard is required, not an SSH-forwarded localhost-only workaround.
- One global installation with profile/project scoping and per-control inheritance/reset.
- Versioned rules, controlled experiments, human approvals for changes with material risk.
- Rich logging and offline diagnostic ZIP self-analysis are standard.
- Token minimisation is a product invariant and must be included in the optimiser's own cost accounting.

## Practical first scan
- Detect installed OMP executable and version; resolve real session roots with the profile/XDG resolver, not a guessed hardcoded path.
- Check for read-only accessible session JSONL, history.db, stats.db, nested subagent sessions, artifact/blob stores and archives. Collect only metadata at first.
- Investigate the official session-stats code and official stats APIs. Report reuse eligibility and version risk.
- Produce a small **synthetic** corpus demonstrating a wrong-position read, a repeated valid read after file change, a failed edit loop, a fork and missing tool result.
- Implement read-only importer + one detector end to end; prove idempotency and provenance.
- Provide a factual baseline report that explicitly flags data incompleteness.

## What is *not* authorised
- Editing historical transcripts, source repositories or OMP core.
- Patching OMP package internals in place.
- Exposing raw historical prompts on a LAN dashboard.
- Enabling a rule that blocks or rewrites tool calls.
- Calling external LLMs without configuration/consent/budgets.
- Publishing sensitive telemetry or enabling inbound network access by default.

## Naming guide
- `observation`: a recorded tool/session fact.
- `finding`: a detector's evidence-backed suspicion.
- `pattern`: a cross-session cluster of comparable findings.
- `hypothesis`: a falsifiable explanation or candidate.
- `experiment`: preregistered measured comparison.
- `rule`: versioned conditional behavioural preference or guard.
- `promotion`: approved change in rule deployment stage.
- `regression`: evidence that a promoted rule now harms safety, quality or cost.

All documents describe targets, not implemented capabilities, unless the state file explicitly says otherwise.
