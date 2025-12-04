# 02 – Problem Statement

Given one or more AI systems (the "core" models), design an **external** AI system that can:

1. Ingest logs, prompts, outputs, and configuration snapshots.
2. Score interactions on various risk dimensions (e.g., bias, hallucination, harmful content).
3. Produce reports and alerts that are understandable to regulators and risk teams.

Constraints:

- Assume only black‑box access where possible (API + logs).
- No PII, secrets, or client data should ever be publicly exposed in this repo.
- Final enforcement remains with humans / institutions.
