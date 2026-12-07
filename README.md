# RATCHET
### Continuous Agent Behaviour Improvement Engine

**Stop repeating the mistake. Keep the improvement.**

RATCHET is a standalone, local-first **continual improvement engine for Oh My Pi (OMP)**. It reads retained agent session history, identifies recurring errors and inefficient behaviours, links them to concrete evidence, proposes alternatives, tests whether they work, and safely preserves the successful improvements.

It optimises **how an agent works**, not the source code the agent produces.

> **Project state — Bootstrap / specification.** This repository currently contains the complete architecture, requirements, roadmap, data contracts, example evidence and OMP/Codex development prompts. It does **not** yet contain a working collector, daemon, dashboard, plugin, installer or autonomous optimiser. Every implementation milestone is still pending.

## Why RATCHET?

Agents can waste resources by re-reading unchanged files, guessing line positions, retrying invalid commands, repeating failed patches, retrieving the same documentation and forgetting previously effective recovery strategies.

RATCHET addresses the cycle:

~~~mermaid
flowchart LR
  A["Observe OMP history"] --> B["Detect repeat behaviour"]
  B --> C["Explain with evidence"]
  C --> D["Propose a better strategy"]
  D --> E["Experiment and verify"]
  E --> F["Safely apply / remember"]
  F --> G["Monitor regressions"]
  G --> B
~~~

**Observation is not proof.** A repeated action may be necessary; historical replay does not establish that an alternative would have succeeded. RATCHET separates evidence, hypotheses and controlled quality-preserving experiments.

## What it will deliver

- **Whole accessible-history analysis:** versioned, incremental, read-only parsing of retained OMP sessions across profiles/projects, preserving forks, lineage, subagents, usage and missing evidence.
- **Deterministic detection:** wrong-range navigation, unchanged rereads, failed edit loops, ineffective command retries, excessive context, duplicated research, missed cache/reuse opportunities and more.
- **Cross-session learning:** group patterns, identify what changed immediately before successful recovery, and retain negative lessons to avoid rediscovering failed solutions.
- **Behavioural fingerprinting:** compare different model/OMP/tool/project environments rather than imposing one universal rule.
- **Evidence-based improvements:** candidates, experiments, independent task-success checks, advisory/shadow recommendations, approvals, bounded canaries, versioned rules and rollback.
- **Native LAN dashboard:** securely reachable from other devices on the LAN without an SSH tunnel, with drill-down history, rework visualisations, experiment results, rules, diagnostics and inherited per-project settings.
- **Sensible operations:** one global install, onboarding, safe updates/uninstall, structured JSONL logs, doctor, rollback and in-memory diagnostic ZIP self-analysis.
- **Lean local operation:** deterministic-first, incremental indexing, optional explicitly budgeted LLM reasoning, no mandatory cloud service.
- **Optional integration:** Mind, WEAVE, Embercache, Tersio, Semantic LSP Bridge, CANOPY and Documenter without hard dependencies.

## First example — stop rereading the wrong file region

An OMP session repeatedly reads lines 1–200, 201–400 and finally 850–940 to find an already named function. RATCHET identifies possible navigation churn and gathers evidence; it does **not** automatically assume the reads were pointless. An experiment tests whether *symbol lookup when a healthy language server is available*, followed by bounded search fallback, preserves correctness while reducing tool and context cost. Only a verified strategy may be promoted.

## Get started developing RATCHET

1. Clone this repository: `git clone https://github.com/Geeboh/RATCHET.git`
2. Read [AGENTS.md](AGENTS.md), [PROJECT_STATE.md](PROJECT_STATE.md) and [Start here](docs/00-START-HERE.md).
3. Paste [OMP kickoff](prompts/OMP-KICKOFF.md) into OMP, or use [Codex kickoff](prompts/CODEX-KICKOFF.md).
4. Work through **M0 compatibility audit**, then a **thin M1 read-only historical importer + NAV-001 detector**; don't start with a fake UI or untested automatic interventions.
5. Record actual test evidence, source compatibility, coverage, cost and milestone status.

RATCHET will eventually provide commands such as `ratchet install`, `ratchet scan`, `ratchet doctor`, `ratchet serve`, `ratchet update` and `ratchet uninstall`, but **none are implemented yet**. Proposed release-based installation and lifecycle are described in [Operations](docs/11-OPERATIONS-AND-DIAGNOSTICS.md). Do not run a non-existent installer.

## Documentation index

| Document | Contents |
|---|---|
| [00 Start here](docs/00-START-HERE.md) | Reading order, decisions and first tasks |
| [01 Vision and principles](docs/01-VISION-AND-PRINCIPLES.md) | Mission, scope, no-harm rules |
| [02 Requirements](docs/02-REQUIREMENTS.md) | P0–P2 requirements and acceptance |
| [03 Architecture](docs/03-ARCHITECTURE.md) | System and component boundaries |
| [04 OMP compatibility](docs/04-OMP-COMPATIBILITY.md) | Upstream reuse audit and migration risks |
| [05 Events and data](docs/05-EVENTS-AND-DATA.md) | Source provenance, graph and schema |
| [06 Detector catalog](docs/06-DETECTOR-CATALOG.md) | Initial behavioural detectors and negatives |
| [07 Scoring](docs/07-SCORING-AND-METRICS.md) | Quality, token and net benefit accounting |
| [08 Experiments](docs/08-EXPERIMENTS-AND-DEPLOYMENT.md) | Trial design, approvals and safe rollout |
| [09 Dashboard UX](docs/09-DASHBOARD-UX.md) | Native LAN information architecture |
| [10 Security and privacy](docs/10-SECURITY-AND-PRIVACY.md) | Threat model, secrets, access, ZIP |
| [11 Operations](docs/11-OPERATIONS-AND-DIAGNOSTICS.md) | Installation and diagnostic lifecycle |
| [12 Integrations](docs/12-INTEGRATIONS.md) | Optional ecosystem interoperability |
| [13 Roadmap](docs/13-ROADMAP-AND-GATES.md) | M0–M8, WBS tasks and hard gates |
| [14 Test plan](docs/14-TEST-PLAN.md) | Fixture and acceptance coverage |
| [15 Risks and decisions](docs/15-RISKS-AND-DECISIONS.md) | ADRs and open choices |
| [16 Research sources](docs/16-RESEARCH-SOURCES.md) | Verified upstream links and source audit |
| [17 Delivery checklist](docs/17-DELIVERY-CHECKLIST.md) | Definition of done and release gate |
| [18 Module plan](docs/18-MODULE-PLAN.md) | Proposed package/code skeleton |
| [19 Resource budgets](docs/19-RESOURCE-BUDGETS.md) | Cost, performance and inference limits |
| [20 Learning loop](docs/20-LEARNING-LOOP.md) | How verified lessons accumulate/decay |
| [21 API and auth](docs/21-API-AND-AUTHORIZATION.md) | Proposed LAN/API access contract |
| [ADR records](docs/adr/README.md) | Decided vs pending architecture choices |
| [Prompt directory](prompts/) | OMP, Codex, detector, security, experiment and release prompts |
| [JSON contracts](contracts/) | Portable event, finding, rule, experiment, integration and config schemas |
| [Synthetic examples](examples/) | Non-operational data and proposals |
| [Bootstrap status](bootstrap/status.json) | Machine-readable pending milestone state |

## Upstream reuse

OMP already provides session history, branch/lineage storage, tool lifecycle hooks, usage statistics and a separate session-stats audit. RATCHET must **verify the installed version** and investigate reuse before rebuilding those components. See [Research sources](docs/16-RESEARCH-SOURCES.md) and [Compatibility](docs/04-OMP-COMPATIBILITY.md). RATCHET is independent of and not officially part of OMP.

## Fundamental safety boundary

No external data export by default. Original OMP sessions remain untouched. No spontaneous edits to OMP core, project source or agent global instructions. No automated remediation without controlled evidence, explicit eligible scope, appropriate approval and rollback.

**Next milestone:** M0 installed-OMP compatibility/reuse audit, followed by one reliable M1 vertical slice.  
**Repository:** https://github.com/Geeboh/RATCHET
