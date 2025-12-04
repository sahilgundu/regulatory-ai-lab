# ADR 0001 – Regulatory AI Scope and Assumptions

**Status:** Draft

**Context**

"Regulatory AI" can mean many things, from internal monitoring tools to state‑level surveillance systems.
This repo needs a narrow, research‑friendly definition.

**Decision**

For this repo, **Regulatory AI** means:

> An external AI system that assists humans in monitoring and constraining other AI systems by analysing logs, prompts, outputs, and configuration metadata.

Assumptions:

- Operates as a **black‑box** auditor whenever possible.
- Does not replace human regulators or ethics committees.
- Is itself subject to independent review and baseline checks.

**Consequences**

- All designs must keep a clear separation between the core AI and the regulator AI.
- Final decisions are always described as human / institutional responsibilities.
