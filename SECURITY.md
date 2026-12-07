# Security policy (bootstrap)

RATCHET is currently a **design/bootstrap**, not a working service. No security guarantees for hypothetical future code are implied. Please report suspected security issues privately to the repository owner using GitHub's private vulnerability reporting if enabled; otherwise contact the owner through a private channel. **Do not open a public issue containing secrets or raw session histories.** Never test against another person's OMP data without permission.

Threat model and mandatory controls: docs/10-SECURITY-AND-PRIVACY.md. The initial implementation must default to read-only and no network egress. Any LAN mode must require explicit bind and authentication. No unapproved tool manipulation or full-history export. Disclose security state and supported versions on each release.
