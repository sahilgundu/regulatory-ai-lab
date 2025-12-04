# Regulatory AI Lab · External Oversight for ML/LLM Systems

> Personal research lab by **Sahil Gundu** — exploring how external governance AIs can monitor other AI systems for compliance, bias, and safety without needing full internal access.

📅 **Start Date:** 5 Dec 2025  
📍 Location: Pune, India  
👤 Owner: Sahil Gundu – Senior Data Engineer (GCP, Azure & Cloud Data Platform)

---

## 🔍 Quick Facts

| Topic | Detail |
|------|--------|
| Focus | What can be checked from **outside the model** |
| Primary Goals | Bias audits, robust monitoring, guardrail enforcement, detecting alignment drift |
| Strategy | **Study-first research lab:** literature → architectures → prototypes |
| Repo Status | Early research — documentation first, code later |
| Commit Philosophy | Incremental growth with visible learning timeline |

---

## 🧩 Problem Statement

Modern AI systems influence finance, healthcare, and civic decisions — yet their decision boundaries shift over time.

We currently **trust**:
- humans to set policies  
- black-box models to follow them  

There is **no independent automated auditor** that:
- evaluates AI behaviour from the outside,
- checks bias/safety policy compliance,
- raises alerts or intervenes when rules break

This lab explores that missing layer.

---

## 🛠️ Concept Pillars

- **External Accountability**
  - No internal access required to verify harmful patterns
- **Bias & Harm Coverage**
  - Detect unfair treatment across groups
- **Robustness to Capture**
  - Avoid manipulation by the audited system
- **Escalation Mechanisms**
  - When to hand control back to humans

---

## 📚 Current Work (Growing)

| Area | Status | Notes |
|------|--------|------|
| Research landscape | 🌱 In progress | Collecting papers, existing governance tooling |
| Problem formalization | 🌱 Started | Models for detectability from external signals |
| Trusted evaluation pipeline | Planned | Stress tests for behaviour drift |
| Prototype “Auditor Agent” | Planned | Initial LLM-on-LLM monitoring experiments |

See `/docs/` + `/adr/` folders for live definitions.

---

## 🔮 Long-Term Direction

Build a **third-party compliance AI** that:
- continuously monitors other AI systems  
- blocks harmful outcomes  
- **acts without leaking sensitive internals**

Aiming for a future where:
> AI systems keep each other honest.

---

## 🤝 Contributing

This is a **personal research space** but feedback is welcome.  
See: `CONTRIBUTING.md`

---

## 🛡️ Ethics & Safety

This work aligns with:
- Transparent risk reduction  
- Human decision authority for high-stakes outcomes  

See: `ETHICS.md` and `SECURITY.md`

---

### ⭐ If this direction resonates…
Watch the repo to follow the journey.

_This lab is part of a dual-track research series:_
- **Regulatory AI Lab** — external oversight
- **AI Meta Awareness Lab** — internal self-awareness

Both growing live with documented progress.
