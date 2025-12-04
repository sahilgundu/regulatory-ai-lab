# Runbook · How to Work With This Repo

## Local Setup

1. Create a fresh Python virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebooks in `notebooks/` or start exploring the docs in `docs/`.

## Typical Research Loop

1. Start with a **research question** documented in `docs/02-problem-statement.md`.
2. Sketch a small prototype in `notebooks/` or `experiments/`.
3. Record findings and limitations in `docs/05-experiments-log.md`.
4. If a design decision becomes stable, capture it as an ADR in `adr/`.

## What This Repo Is *Not*

- It is not a production system.
- It is not an official policy or safety framework.
- It is not a replacement for external audits, regulators, or human review.
