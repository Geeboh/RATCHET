# 12 — Optional integrations and reusable ecosystem contracts

RATCHET is useful standalone. Existing complementary projects may consume or contribute signals, but must not be required to install, scan, analyze or open the dashboard.

## Integration protocol
Versioned opt-in read-only interchange first; each adapter declares:
- `adapter_id`, `adapter_version`, compatibility/capabilities, user-consented scopes.
- Direction: inbound hints, outbound findings, advisory recommendation, or explicitly approved control.
- Privacy classification, data retention, supported envelope schema, max size, auth and health.
- Correlation/provenance IDs so RATCHET never double counts events.
- Idempotency, offline queue and failure fallback; no circular learning side effects.
- Clear owner and upgrade/rollback responsibility.

## Proposed adapters
| Project | Desired value | Boundary |
|---|---|---|
| OMP core | Session/hook observability; optional future behavioural advice | No permanent core fork; versioned adapter |
| OMP `session-stats` / `packages/stats` | Reuse efficient ingestion/accounting/analytics | Read-only or supported API; avoid DB writes |
| Mind | Verified behavioural lessons and scoped reusable guidance | Only E4/E5 promoted rules, not speculative raw transcripts |
| WEAVE | Evidence of missed verified-asset reuse or needless regeneration | Lookup/compatibility hints; no automatic code replacement |
| Embercache | Missed cache hits, stale assumptions, invalidation lessons | Provenance and correctness precede speed |
| Tersio | Usage/context compression observations and cost metrics | Avoid double counting billed vs heuristic tokens |
| Semantic LSP Bridge | Symbol navigation and semantic lookup decisions | Availability/health/symbol ambiguity are eligibility checks |
| CANOPY | Display read-only health, progress, waste and approved controls | Manifest discovery + scoped API; no dependency |
| Documenter | Render redacted executive/engineering reports | Export contract, no raw prompts by default |

## Integration discovery
User installs RATCHET once globally; dashboard may discover optional local services through configurable manifests or explicit endpoints. No uncontrolled network scanning. Display service version, capabilities, permission scope, status, sync direction, last sync and remedy for incompatibility.

## Export envelope
~~~json
{
  "schema_version": "1.0.0",
  "producer": {"name":"ratchet","version":"pending"},
  "kind": "ratchet.finding.summary",
  "created_at": "2026-12-07T00:00:00Z",
  "redacted": true,
  "provenance": {"finding_id":"f-demo", "detector":"NAV-001", "evidence_level":"E1"},
  "scope": {"project_token":"redacted"},
  "payload": {"title":"Possible wrong-range navigation loop","confidence":0.74}
}
~~~
Other services must treat exports as **data** and may not automatically execute suggested commands, change prompts or start remediation.

## Future control adapter
If a controller is permitted to invoke rule state transitions, require mutual identity, explicit scoped capability, audit entry and confirmation for high-impact changes. Observer endpoints remain separately read-only.

## Licensing
Record provenance, license, upstream version and redistribution obligations before importing another project's code. Reimplement only if justified; default to interoperable API contracts.
