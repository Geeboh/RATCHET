# 09 — Native LAN dashboard and user experience

RATCHET must offer a **real LAN-served dashboard** on an explicitly configured address, not a localhost UI reachable only by an SSH tunnel. **Authentication is mandatory** before remote access. Default to localhost until the owner enables LAN mode.

## Core navigation
~~~text
RATCHET
  Overview
  History
    Sessions / Projects / Profiles / Models / Tools
    Session drill-down / Call timeline / Evidence references
  Waste Explorer
    Detectors / Patterns / Heatmap / Rework loops
  Improvement Lab
    Hypotheses / Experiments / Comparison / Candidates
  Rules
    Advisory / Shadow / Approved / Canary / Active / Rollbacks
  Diagnostics
    Import health / Gaps / Logs / ZIP analysis / Doctor
  Settings
    Global / Profiles / Projects / Integrations / Privacy
  Administration
    Auth / Storage / Migration / Update / Reset / Troubleshoot
~~~

## Overview layout
Top line: time window, observed source set, coverage percent, OMP versions, last import, system health. KPI row: sessions processed, unique repeat-patterns, estimated potential waste **(not proven savings)**, verified experiment improvement, success/quality, detector false positives, optimiser overhead. Below: "where time/tokens go" waterfall; rework by category; top actionable patterns with evidence; detection vs remediation timeline; integration health.

Always label synthetic/sample data in design/dev mode. No invented statistics in production UI.

## Visualisation system
- **Attempt timeline:** read/search/edit/command/error/repair steps; events clickable.
- **Rework graph:** loop edges from failure to retry and resolution.
- **Waste treemap:** observed waste class, project and tool, with uncertainty.
- **Sunburst:** global -> project -> model -> detector; drill-down retains parent outline as navigable shell.
- **Heatmap:** type of issue × model/environment; show denominator, confidence and coverage.
- **Before/after chart:** experiment arms, success, p50/p95 cost and token distribution, uncertainty intervals.
- **Rule funnel:** proposed -> triaged -> tested -> approved -> canary -> active or reverted.
- **Cost explorer:** actual usage vs heuristic exposure vs measured savings vs analyser overhead (visually separated).
- **Context idle panel:** key metrics and instructions when no selection/hover exists.
- Breadcrumbs and side-pane drill-down. Hover/touch focus reveals details; no hover-only crucial controls. Consistent visual grammar for parent containers.

## Finding detail
Header ID, severity, confidence, detector version and state. Show: plain-language description, exact observed sequence, alternative possibilities, upstream evidence links (safe permission check), scope and coverage, estimated range **marked unverified**, counterexamples, feedback buttons, related patterns, optional hypothesis and experiment. Allow CSV/JSON/Markdown export of **redacted** subset.

## Experiment detail
Population, inclusion/exclusion, control/treatment, preregistration, task outcome, baseline imbalance, cost/time distribution, quality gates, trial status, reviewer, approvals, canary exposure, rollback actions. Never show "savings" as proven before quality gate.

## Settings UX
Global defaults -> profile overrides -> per-project overrides. Each setting displays resolved value and provenance ("global", "profile", "project"). Actions: restore inheritance per field/section/all; reset all project settings to defaults (confirmation + export backup); view effective config and diff; validate before apply. Configuration changes audited with before/after redacted values.

## Administration
Doctor + guided fix (safe plan preview, no unapproved destructive actions), schema version/import status, source mount/access checks, LAN authentication/TLS config, data retention, token budget, outbound LLM consent, integrations, updates, rollback, source include/exclude, storage and scheduler. Display service identity/host/port and how remote LAN clients connect.

## Onboarding
First run: select OMP profiles and session sources; show privacy implications; choose metadata-only vs redacted evidence; set scan concurrency; choose localhost vs authenticated LAN; opt in/out of remote inference; run health checks; first read-only scan. A reset re-opens onboarding without deleting sources by surprise.

## Native LAN security
- Only bind `0.0.0.0` or a LAN NIC after explicit operator selection; show actual reachable URL.
- Password/session or trusted proxy identity with CSRF/session protections, rate limiting and role checks.
- Network firewall guidance; support HTTPS/reverse proxy where appropriate, do not assume private LAN is trusted.
- Sensitive source snippets require higher permission than aggregate dashboard.
- No remote arbitrary filesystem browsing by default; if later added, constrain to configured base roots.
- SSE/WebSocket live updates authenticated, capped and backpressure-safe.

## Acceptance
Keyboard-only accessible path through every action, mobile/desktop layout, async loading, no giant raw payloads, robust empty/error states, drill-down provenance, privacy-safe default views, working native LAN access on a second device, no SSH forwarding, functional reset/inheritance controls.
