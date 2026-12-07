# Specialist prompt — deterministic detector

Implement or review one detector with ID [DETECTOR_ID] using docs/06-DETECTOR-CATALOG.md and contracts/finding.schema.json.

Required:
1. Document eligible events, time/task window, required provenance and prerequisites.
2. Define precise signal and which uncertainties force "unknown"/no finding.
3. Build pure deterministic implementation with bounded memory; no LLM.
4. Add at least 3 positives and 5 adversarial negatives (changed file, intentional retry, fork branch, missing result, incompatible tool version where relevant).
5. Generate redacted evidence references, detector/version metadata, confidence calibration and upper/lower **estimated** waste bounds.
6. Benchmark detector overhead and record input coverage.
7. Do not mutate OMP source, source transcripts or active rules.
8. Report precision/test limitations and recommended validation experiment.

Output: paths changed, algorithm, test commands/results, false-positive analysis, docs and status update. Treat "saving tokens" as a hypothesis until tested.
