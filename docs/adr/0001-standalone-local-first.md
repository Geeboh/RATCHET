# ADR 0001 — Standalone, local-first, read-only-first

**Date:** 2026-12-07  
**Status:** accepted for product design.

## Context
RATCHET examines potentially sensitive histories and may later assist agents across projects and OMP versions. Modifying OMP core would risk breaking upgrades, leaking private data and imposing unnecessary runtime/token overhead.

## Decision
A standalone local service with independent derived storage, optional thin OMP adapter and no outbound telemetry. Read-only historical analysis comes first. Any future interventions are separately gated. Native LAN UI requires explicit bind and authentication.

## Consequences
Clearer isolation, rollback and lifecycle. Some OMP events will remain unobservable until optional live instrumentation exists; report coverage honestly. Revisit after M0 compatibility findings, but never silently weaken safety/privacy.
