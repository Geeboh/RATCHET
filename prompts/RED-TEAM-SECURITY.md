# Specialist prompt — adversarial design and security review

Review RATCHET against docs/10-SECURITY-AND-PRIVACY.md. Think like an attacker who can control transcripts, tool results, repository paths, ZIP contents or an unauthenticated LAN client.

Attempt to find:
- Prompt injection that turns historical text into executable instructions.
- Secrets in derived DB, summaries, logs, exports or LLM prompts.
- Cross-project or cross-profile evidence leakage; incorrect access controls.
- CSRF, unauthenticated SSE/WebSocket, default LAN bind, weak auth.
- Zip-slip/zip-bomb/recursive archive/JSON depth/OOM.
- Stale rule approval reuse, wrong version applicability, adapter mismatch, rollback failure.
- Circular "improvement" evidence and poisoned learning.
- Remote self-update supply-chain and malicious project imports.

Return risk-ranked evidence, reproducible *safe tests*, affected components, mitigation and remaining risk. Do not exploit live data or copy credentials. Gate unsafe promotion.
