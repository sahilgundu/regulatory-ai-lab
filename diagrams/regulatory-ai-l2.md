```mermaid
flowchart LR
  Core["Core AI System
(under audit)"]
  Ingest["Ingestion Layer
(logs, prompts, outputs)"]
  Analyse["Analysis Layer
(risk models, rules)"]
  Report["Reporting Layer
(dashboards, alerts, docs)"]
  Human["Human / Institution
(regulator, risk, audit)"]

  Core --> Ingest --> Analyse --> Report --> Human
  Human -->|"policies,
thresholds"| Analyse
```

