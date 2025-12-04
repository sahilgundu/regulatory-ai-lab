# Security & Data Policy

- No production credentials, API keys, or secrets should ever be committed.
- Use environment variables or local configuration that is **ignored** by Git.
- Only use synthetic, toy, or already‑public benchmark datasets.
- If you accidentally commit sensitive material, rotate the secret immediately and open a PR to remove it from history.

This repo is about **patterns and research**, not live deployment.
