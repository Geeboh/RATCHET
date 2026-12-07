# 21 — Proposed dashboard/API and authorization contract

**Specification for M3+, not implemented.** REST/JSON versioned API with optional authenticated SSE; exact shapes finalized in M3 ADR after M1/M2 services exist.

## Candidate endpoints
| Method | Path | Access |
|---|---|---|
| GET | /api/v1/health | Minimal health only; no paths or secrets |
| GET | /api/v1/status | Reader; import health and coverage |
| GET | /api/v1/sources | Owner; safe source metadata |
| POST | /api/v1/sources/validate | Owner; bounded read-only preflight |
| GET | /api/v1/sessions | Reader; scoped, paginated and redacted |
| GET | /api/v1/sessions/{id}/timeline | Reader; permission-filtered evidence |
| GET | /api/v1/findings | Reader; filters, coverage and confidence |
| GET | /api/v1/findings/{id} | Reader; evidence summary |
| POST | /api/v1/findings/{id}/feedback | Editor; audited feedback |
| GET | /api/v1/patterns | Reader; scoped aggregates |
| GET | /api/v1/experiments | Reader; real vs simulated labelled |
| POST | /api/v1/experiments/plan | Editor; no active deployment |
| GET | /api/v1/rules | Reader; immutable versions and states |
| POST | /api/v1/rules/{id}/propose | Editor; proposal only |
| POST | /api/v1/rules/{id}/approve | Owner; version-specific step-up approval |
| POST | /api/v1/rules/{id}/rollback | Owner or emergency operator |
| POST | /api/v1/killswitch | Owner/local emergency operator |
| GET | /api/v1/config/effective | Scoped reader; no secrets |
| PATCH | /api/v1/config/overrides | Owner; versioned inheritance/reset |
| POST | /api/v1/diagnostics/analyse | Owner; bounded in-memory ZIP |
| GET | /api/v1/events | Authenticated, backpressure-safe SSE |

## Roles
- Reader: permitted aggregated redacted data only.
- Editor: reviewer dispositions and candidate drafts; no active deployment.
- Owner: source/privacy config, experiment approval, rollout controls.
- Emergency operator: local limited kill-switch and rollback; no export implied.

## API correctness
Every listing includes schema version, items, cursor, total if known, source coverage and warnings. Typed errors include trace ID, retryability and sanitized explanation. Pagination/query limits are bounded; expose no original raw session payload by default.

## Auth and safety
Explicit LAN bind + auth, origin checks, CSRF on state-changing requests, scoped permissions checked on each evidence query, secure session management and rate limits. No high-privilege token in static dashboard JS. Trusted proxy mode requires explicit allowlist and direct bypass prevention. State mutations need idempotency key and expected resource version.

## Audit and rollback
Rule promotion binds approval actor, exact immutable rule version, time, scope, evidence, experiment and lease. No observer or optional connector may approve itself. A kill-switch must be available independent of model/provider connectivity.
