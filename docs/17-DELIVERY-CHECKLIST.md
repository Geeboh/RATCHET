# 17 — Delivery and handoff checklist

## Initial bootstrap inventory
- [x] RATCHET named and scoped; repository creation assigned to owner.
- [x] Full architecture/requirements/roadmap and privacy spec.
- [x] Detector catalog and examples; schema drafts.
- [x] OMP/Codex kickoff and specialist prompts.
- [x] Project state and machine-readable milestone status.
- [ ] Actual installed OMP compatibility audit (M0).
- [ ] Functional working importer/detectors (M1).
- [ ] Functional installer/update/uninstall and dashboard (later milestones).
- [ ] Automated measurable improvements (M6+).

## For every milestone delivery
- [ ] Describe what exists vs what remains design only.
- [ ] Link commit(s), state files and completion gate.
- [ ] List touched/new files and tests with observed outcomes.
- [ ] Provide normal and failure-path demo and reproducible commands.
- [ ] Show evidence coverage/limitations, cost of RATCHET itself.
- [ ] Show no unintended source/history mutation.
- [ ] Review privacy/security, portability and licensing.
- [ ] Update docs/contracts/examples/config with changes.
- [ ] Back up/migrate user data safely; include rollback.
- [ ] Record blocker, owner and next action; no silently deferred work.

## Before any public release
- [ ] Release artifacts built reproducibly on documented platforms.
- [ ] Checksums/signatures verified; release provenance noted.
- [ ] Installer, update and uninstall test including no-root path.
- [ ] Upgrade/downgrade schema scenario covered.
- [ ] Default no egress; localhost default; authenticated LAN option tested.
- [ ] Diagnostic ZIP and self-analysis verified safe.
- [ ] No secrets/raw transcripts in release bundle, logs or docs.
- [ ] Accessibility and native LAN UI flow demonstrated.
- [ ] M0–M8 milestone claims aligned with evidence.
- [ ] Third-party license and redistribution obligations satisfied.

## Kickoff handoff text
Use `prompts/OMP-KICKOFF.md` for OMP or `prompts/CODEX-KICKOFF.md` for Codex. Specify explicitly: **Begin M0 and a thin M1 slice only; no premature auto-interventions.**
