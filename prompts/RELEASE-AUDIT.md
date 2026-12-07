# Specialist prompt — release and installer audit

Act as independent release engineer. Audit RATCHET release against docs/11-OPERATIONS-AND-DIAGNOSTICS.md, docs/17-DELIVERY-CHECKLIST.md and the current milestone.

Verify:
- Official release tag matches immutable artifact, checksum/attestation and update manifest.
- install/update/uninstall/rollback tested non-root and in supported LXC environment.
- No default cloud egress, no LAN exposure before explicit auth/config.
- Backup/migration/restore and data retention preserve OMP history.
- Diagnostic ZIP analyser is safe, no extraction or secret leakage.
- All CLI commands advertised actually exist; fix docs if not.
- Reproducible build, license/third-party inventory, exact supported OMP versions.
- Rollback compatibility including DB downgrade constraints.
- Smoke test on fresh install, update from previous release, reinstall and purge-data confirmation.

Output release candidate PASS/BLOCK with evidence; never publish release without permission.
