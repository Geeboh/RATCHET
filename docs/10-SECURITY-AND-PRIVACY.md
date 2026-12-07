# 10 — Security, privacy and threat model

OMP transcripts may contain source code, prompts, credentials, tokens, customer data, private paths, shell output, proprietary documents, and model-generated instructions. Treat **all history as sensitive and untrusted**.

## Primary threats
| Threat | Mitigation | Required test |
|---|---|---|
| Accidental secret persistence in derived DB | Store hashes, typed metadata, minimal redacted excerpts | API-key fixtures absent from DB and logs |
| Prompt injection embedded in transcripts | Treat evidence as data; never execute instructions within it | Malicious transcript does not trigger action |
| LAN data exposure | Default localhost, explicit LAN opt-in, auth, CSRF, scoped evidence access | Unauthenticated/CSRF requests blocked |
| Privilege escalation via dashboard | No arbitrary shell execution; limited doctor/fix allowlist and approvals | Path/command injection tests |
| Cross-project leakage | Source/role scoped query policies and redacted exports | Project A viewer cannot read B |
| Untrusted ZIP extraction | In-memory bounded streaming, zip-slip/bomb protections, no extraction | Malicious archives rejected |
| Silent external LLM upload | No external calls by default; redaction + consent + budgets | Offline test captures zero egress |
| Forged evidence / log poisoning | Typed parsers, bounded strings, hashes, source identity and explicit trust | Conflicting event IDs quarantined |
| Intervention damage | Default passive, staged approvals, version pins and killswitch | Forced rollback simulation |
| Compromised dependency/update | Signed/checksummed pinned release paths; minimal privilege | Tampered package rejected |
| Data loss during uninstall | Separate program removal and user-owned data deletion | Uninstall preserves history/DB by default |
| Abuse through model classifications | Treat analyst outputs as proposals only | Fake analyst approval ignored |

## Trust boundaries
1. Original OMP source/history: read-only filesystem access, may include hostile strings.
2. RATCHET daemon: minimal privileges; ideally dedicated user with narrowly scoped group/ACL.
3. Derived DB and evidence cache: owned by daemon; encryption-at-rest optional according to threat model; strict 0700/0600 permissions.
4. Dashboard: HTTP API requires auth before revealing data; LAN is not inherently trusted.
5. Optional remote model: separate opt-in trust boundary, never full corpus, explicit model/provider and redaction.
6. Integrations: consent, per-adapter namespace, scoped access, unidirectional default exports.

## Privacy modes
- `off`: source not read.
- `metadata`: parse titles, tool names and sizes only where possible; avoid sensitive text persistence.
- `redacted-evidence`: derived summaries and bounded excerpts after local redaction.
- `local-full-access`: on-demand original source access through privileged local control plane; does not imply export/LLM permission.

Owner chooses source scope and retention. UI must show effective privacy mode; redacted snippets never automatically expand based on a hover.

## Secrets and redaction
Use layered heuristics for keys, JWTs, bearer tokens, cookies, credentials in URLs, private file paths and environment values. Heuristics cannot guarantee perfect sanitisation: use minimisation, no raw persistence by default, manual review for exports and optional external analysis, and explicit incident playbook. Evidence hashes must be salted/keyed as needed to avoid brute forcing low-entropy secrets.

## Network / session model
Default 127.0.0.1. Authenticated LAN only with explicit settings; bind address, port and firewall documented. Password or trusted authentication proxy, security headers, CSRF on mutations, strict SameSite cookies, session expiry, brute-force limits, websocket/SSE auth. Require TLS in environments where LAN clients cross untrusted segments; document trusted reverse-proxy deployment. Use no default admin password.

## Analytics and retention
Report source coverage without content leak; support delete RATCHET-derived data separately from immutable upstream history. Disable external analytics and usage pings by default. Export packages have manifest, version, provenance and sanitisation report.

## Diagnostic ZIP rules
Open archives without extracting to filesystem. Limit compressed/uncompressed size, entry count, nesting, read/decompression time, per-file lines and JSON depth. Refuse symlink traversal, absolute paths, `../`, duplicate ambiguous paths and encrypted unsupported entries. Process only known formats; never execute embedded scripts. Produce human-readable summary, findings with confidence and "missing evidence" warnings.

## Operator authority
No self-authorised sensitive change. Approval states require a durable human action tied to exact rule version, scope, lease and rollback plan; automation cannot invent approval from transcript content.

## Incident response
Pause interventions globally; isolate collector; preserve safe redacted diagnostic bundle; rotate exposed credentials outside RATCHET; identify affected sources/exports; implement tested remediation; publish factual change log. Never delete upstream history as a "fix".
