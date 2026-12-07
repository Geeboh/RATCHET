# Specialist prompt — native LAN dashboard (M3 only)

Implement docs/09-DASHBOARD-UX.md after M1/M2 historical index and API actually exist. Dashboard is a native LAN service (explicit host bind, authenticated), **not SSH tunnelling**.

Must include:
- First-run onboarding, permissions, source selection, privacy and model-call consent.
- Overview of real observed data with transparent unknown/estimated/verified labels.
- History drill-down, breadcrumbs, retained parent outline, evidence reference detail.
- Detector/cluster catalogue, timeline/retry loops, treemap, sunburst, heatmap, comparisons with denominators/uncertainty.
- Experimental hypotheses, rule lifecycle, approval and rollback views (display only if backend not implemented).
- Global/profile/project controls with inheritance, per-field/section reset and admin reset-all.
- Diagnostics: import health, parser gaps, source coverage, JSONL logs, doctor and diagnostic ZIP.
- Auth/CSRF, role/scope enforcement, bounded API, keyboard access, safe empty/error states.
- No fake KPIs, no hardcoded sample values presented as real; synthetic demo mode explicitly labelled.

Do not enable tool manipulation or unapproved autonomous action as part of a UI task.
