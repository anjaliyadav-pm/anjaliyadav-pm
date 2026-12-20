# Anjali Yadav

### Enterprise AI, Cloud ERP & Financial Infrastructure Product Manager

*Building measurable, governed, and commercially viable AI products across Enterprise Cloud ERP, EU Post-Trade Digital Securities, and 10M+ Scale Retail FinTech.*

---

### How I Approach Enterprise AI & FinTech Product Decisions

| Product Question | My Approach | Project Evidence |
| :--- | :--- | :--- |
| How do we move from vague AI ideas to buildable specs? | BMAD Method + Spec-Driven Development (SDD) → OpenAPI 3.1 → CI UAT | [bmad-sdd-erp-blueprint](https://github.com/anjaliyadav-pm/bmad-sdd-erp-blueprint) (v1.0.0) |
| Can enterprise users trust ERP copilot outputs? | Golden-dataset evals (FI/MM/SD/EWM), `pass^3` stability & Go/No-Go gate | [erp-copilot-eval-gate](https://github.com/anjaliyadav-pm/erp-copilot-eval-gate) (v1.0.0) |
| When should post-trade workflows use AI vs. deterministic rules? | Architecture Decision Records (ADRs), T+1 exception triage & HITL | [posttrade-ai-reconciler](https://github.com/anjaliyadav-pm/posttrade-ai-reconciler) (v1.0.0) |
| Should we build native AI, buy partner AI, or deploy custom RAG? | Quality-adjusted unit economics, token COGS & adoption S-curve modeling | [enterprise-ai-roi-studio](https://github.com/anjaliyadav-pm/enterprise-ai-roi-studio) (v1.0.0) |
| How do we ship AI safely to 10M+ retail finance users? | Suitability guardrails, PII redaction, red-team suites & latency NFRs | [wealthtech-ai-guardrails-lab](https://github.com/anjaliyadav-pm/wealthtech-ai-guardrails-lab) (v1.0.0) |
| What actions should an ERP AI agent be allowed to execute? | MCP tool boundaries, Segregation of Duties (SoD) & 3-tier approvals | [erp-agent-sod-mcp-sandbox](https://github.com/anjaliyadav-pm/erp-agent-sod-mcp-sandbox) (v1.0.0) |

---

### Featured 6/6 CI-Verified Portfolio (100% Synthetic Reference Labs)

| # | Project | Live Interactive Demo | CI Status |
| :- | :--- | :--- | :-: |
| 1 | **[BMAD & SDD Cloud ERP Blueprint](https://github.com/anjaliyadav-pm/bmad-sdd-erp-blueprint)** — Spec-Driven Development (SDD) & BMAD multi-agent workflow connecting Product Briefs, PRDs, OpenAPI 3.1 contracts & automated UAT for Order-to-Cash AI | [Launch Traceability App ↗](https://anjaliyadav-pm.github.io/bmad-sdd-erp-blueprint/) | [![CI](https://github.com/anjaliyadav-pm/bmad-sdd-erp-blueprint/actions/workflows/sdd-uat-gate.yml/badge.svg)](https://github.com/anjaliyadav-pm/bmad-sdd-erp-blueprint/actions/workflows/sdd-uat-gate.yml) |
| 2 | **[Enterprise ERP Copilot Eval Gate](https://github.com/anjaliyadav-pm/erp-copilot-eval-gate)** — Synthetic golden-dataset benchmark across Finance (FI), Procurement (MM), Sales (SD) & Warehouse (EWM) with `pass^3` stability and Go/No-Go CI gating | [Launch Scorecard ↗](https://anjaliyadav-pm.github.io/erp-copilot-eval-gate/) | [![CI](https://github.com/anjaliyadav-pm/erp-copilot-eval-gate/actions/workflows/erp-eval-gate.yml/badge.svg)](https://github.com/anjaliyadav-pm/erp-copilot-eval-gate/actions/workflows/erp-eval-gate.yml) |
| 3 | **[Post-Trade Digital Securities AI Reconciler](https://github.com/anjaliyadav-pm/posttrade-ai-reconciler)** — Simulates EU post-trade T+1 settlement exception triage, digital securities issuance automation & deterministic-vs-AI routing | [Launch Simulator ↗](https://anjaliyadav-pm.github.io/posttrade-ai-reconciler/) | [![CI](https://github.com/anjaliyadav-pm/posttrade-ai-reconciler/actions/workflows/posttrade-ci.yml/badge.svg)](https://github.com/anjaliyadav-pm/posttrade-ai-reconciler/actions/workflows/posttrade-ci.yml) |
| 4 | **[Enterprise AI Adoption & ROI Studio](https://github.com/anjaliyadav-pm/enterprise-ai-roi-studio)** — Interactive Build-vs-Partner-vs-RAG unit economics & adoption simulator with human-review overhead and downloadable executive memo | [Launch Studio ↗](https://anjaliyadav-pm.github.io/enterprise-ai-roi-studio/) | [![CI](https://github.com/anjaliyadav-pm/enterprise-ai-roi-studio/actions/workflows/roi-gate.yml/badge.svg)](https://github.com/anjaliyadav-pm/enterprise-ai-roi-studio/actions/workflows/roi-gate.yml) |
| 5 | **[10M-Scale WealthTech AI Guardrails Lab](https://github.com/anjaliyadav-pm/wealthtech-ai-guardrails-lab)** — Red-team & policy engine enforcing investment suitability, PII redaction, compliant collections tone, and P95 latency/cost budgets | [Launch Guardrails Lab ↗](https://anjaliyadav-pm.github.io/wealthtech-ai-guardrails-lab/) | [![CI](https://github.com/anjaliyadav-pm/wealthtech-ai-guardrails-lab/actions/workflows/guardrails-ci.yml/badge.svg)](https://github.com/anjaliyadav-pm/wealthtech-ai-guardrails-lab/actions/workflows/guardrails-ci.yml) |
| 6 | **[ERP Agent SoD & MCP Boundary Sandbox](https://github.com/anjaliyadav-pm/erp-agent-sod-mcp-sandbox)** — A2A Agent Card, MCP tool-permission tiers, Segregation of Duties (SoD) conflict checker & SHA-256 hash-chained audit trail | [Launch Governance Lab ↗](https://anjaliyadav-pm.github.io/erp-agent-sod-mcp-sandbox/) | [![CI](https://github.com/anjaliyadav-pm/erp-agent-sod-mcp-sandbox/actions/workflows/mcp-sod-gate.yml/badge.svg)](https://github.com/anjaliyadav-pm/erp-agent-sod-mcp-sandbox/actions/workflows/mcp-sod-gate.yml) |

---

### Compact AI Product Operating System

```mermaid
flowchart LR
    A["Discovery & Partner Value"] --> B["BMAD & SDD Specs"]
    B --> C["Rapid Prototype (MVP)"]
    C --> D["Evals, SoD & Guardrails"]
    D --> E["Unit Economics & KPIs"]
    E --> F{"Release Gate Pass?"}
    F -->|No| B
    F -->|Yes| G["GTM Enablement & Monitor"]
    G --> A
```

**Background:** AI Product Management at **SAP** (Walldorf, Germany — Cloud ERP & Business AI Ecosystem). Previously **Deutsche Börse AG** (Frankfurt — D7 Digital Securities & OMNIA KPIs) and **Bajaj Finserv** (Pune — 10M+ user Digital Investment Platforms). M.Sc. Business Consulting at Hochschule Furtwangen University.  
**Credentials:** PMP · Lean Six Sigma Black Belt · AI-Empowered SAFe® PO/PM · PSPO I · PSM I · SAP FI / SD / MM / BTP / EWM / SAC Certified.  
**Connect:** [LinkedIn](https://www.linkedin.com/in/anjali028/) · `yadav.anjali28@outlook.com`

> **Disclaimer:** All repositories in this portfolio are independent personal reference labs built on personal hardware using **100% synthetic data**. Domain workflows (Enterprise ERP, Post-Trade Digital Securities, Retail WealthTech) and regulatory control mappings (EU AI Act, DORA, SoD) are educational demonstrators only and do not represent proprietary systems, formal certifications, or any current or former employer.
