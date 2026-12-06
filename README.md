# Gap assessment for a financial institution: ISO/IEC 27001 + ISO/IEC 42001, mapped to DORA and the EU AI Act

A portfolio project that designs a small **Integrated Management System (IMS)** for a fictional Belgian bank with the profile of a large *significant institution* (supervised by the ECB, ~12,000 staff, own data centres, an ISO/IEC 27001 certificate limited to data-centre operations): an Information Security Management System (ISMS, ISO/IEC 27001:2022) and an AI Management System (AIMS, ISO/IEC 42001:2023) that share one set of management processes, mapped to:

- **DORA**, Regulation (EU) 2022/2554 on digital operational resilience for the financial sector
- **EU AI Act**, Regulation (EU) 2024/1689, as amended by the Digital Omnibus on AI (2026)

with a bridge to **NIS2 / CyberFundamentals (CyFun®)** for non-financial clients.

> **Disclaimer.** *Lowland Credit Bank SA/NV*, *CloudCo*, *FinModel Ltd* and *LLMCo* are fictional, and so are all the gaps described. Any resemblance to real organisations is coincidental. This is a learning and portfolio project, not legal advice. ISO standards are copyrighted: this repo refers to clause and control **numbers** and describes them in its own words; it never reproduces ISO text. EU legislation is free to reuse.

## What this project is, in GRC terms

An **integrated GRC readiness (gap) assessment**, which is phase 1 of an ISMS/AIMS implementation: scoping, risk assessment and regulatory gap analysis. In practice:

1. **Context and scoping** (clause 4): who the client is, which regulations bind it, where the management system starts and stops.
2. **AI inventory and AI Act classification**: which AI systems exist, which are high-risk, whether the bank is provider or deployer.
3. **Risk assessment and AI impact assessment** (clause 6.1): one method, one register, plus a fundamental rights impact assessment.
4. **Statement of Applicability, crosswalk and treatment plan** (clause 6.1.3): which controls treat which risks, which DORA and AI Act articles each control supports, and who does what by when.
5. **GRC as code**: the registers are YAML files, validated by a script and a GitHub Action, and the Markdown views are generated from them.

## The idea: one thin vertical slice

Instead of documenting everything a bank would need, the project follows **one service end to end**: consumer credit decisioning, powered by an AI credit-scoring model. Credit scoring is where all four frameworks overlap:

| Framework | Why credit scoring is in scope |
|---|---|
| ISO/IEC 27001 | Confidential customer and financial data on bank and cloud infrastructure |
| ISO/IEC 42001 | An AI system that makes or supports decisions about people |
| DORA | Credit granting is a critical function running on ICT systems and ICT third parties |
| EU AI Act | Creditworthiness assessment of natural persons is high-risk (Annex III, point 5(b)) |

## Results at a glance

| | |
|---|---|
| AI systems inventoried | 4 (2 high-risk, 1 limited risk, 1 minimal risk) |
| Risks assessed | 12: 1 critical, 9 high, 2 medium before treatment; all within appetite (≤ 9) after planned treatment |
| Controls in the SoA slice | 54: 22 from ISO/IEC 27001, 25 from ISO/IEC 42001, 7 bank-specific regulatory controls (2 justified exclusions) |
| Controls serving DORA **and** the AI Act at once | 20 |
| Treatment actions | 13 (5 × P1 because the legal duty already applies) |
| Key decisions | Buy, not build, the next scoring model (bank becomes an AI Act *deployer*); keep laptops out of scope; comply fully with AI Act deployer duties at go-live |

**Nine gaps in four themes** (from the kickoff interview):

| Theme | Gaps |
|---|---|
| Customers and AI decisions | F-01 declines with no human review · F-02 rejection letters explain nothing · F-03 no monitoring between annual validations |
| People and governance | F-04 credit analysts never trained on AI · F-05 no AI policy, no AI inventory |
| Security and data | F-06 customer data on laptops · F-07 decision logs deleted after 90 days · F-08 AI incidents not in the incident process |
| Suppliers | F-09 cloud contract with no audit rights and no exit plan |

## How the pieces connect

```mermaid
flowchart LR
    F["Gaps<br/>F-01…F-09"] --> R["Risks<br/>R-01…R-12"]
    C["Context issues<br/>I-01…I-12"] --> R
    IA["AI impact<br/>assessment / FRIA"] --> R
    R --> S["Controls (SoA)<br/>27001 + 42001 + LCB-REG"]
    S --> X["Crosswalk<br/>DORA · AI Act"]
    R --> T["Treatment plan<br/>T-01…T-13"]
    S --> T
```

`scripts/grc.py` checks this chain: every gap leads to a risk, every risk to applicable controls and an action, every residual risk within appetite.

## Repository structure

```
.
├── README.md
├── data/                          # single source of truth (edit these)
│   ├── facts.yaml
│   ├── ai-systems.yaml
│   ├── risks.yaml
│   ├── controls.yaml
│   ├── treatments.yaml
│   └── regulations.yaml
├── docs/
│   ├── 01-context/
│   │   ├── 01-client-profile.md
│   │   ├── 02-context-and-interested-parties.md
│   │   └── 03-scope.md
│   ├── 02-ai-inventory/
│   │   ├── 01-ai-system-inventory.md        (generated)
│   │   └── 02-ai-act-classification.md
│   ├── 03-risk/
│   │   ├── 01-risk-methodology.md
│   │   ├── 02-risk-register.md              (generated)
│   │   └── 03-ai-impact-assessment.md
│   ├── 04-controls/
│   │   ├── 01-statement-of-applicability.md (generated)
│   │   ├── 02-crosswalk.md                  (generated)
│   │   └── 03-risk-treatment-plan.md        (generated)
│   ├── 05-nis2-cyfun-bridge.md
│   └── decision-log.md
├── scripts/grc.py
├── requirements.txt
└── .github/workflows/grc.yml
```

## Reading order

1. [Client profile](docs/01-context/01-client-profile.md) → [Context and interested parties](docs/01-context/02-context-and-interested-parties.md) → [Scope](docs/01-context/03-scope.md)
2. [AI inventory](docs/02-ai-inventory/01-ai-system-inventory.md) → [AI Act classification](docs/02-ai-inventory/02-ai-act-classification.md)
3. [Risk methodology](docs/03-risk/01-risk-methodology.md) → [Risk register](docs/03-risk/02-risk-register.md) → [AI impact assessment / FRIA](docs/03-risk/03-ai-impact-assessment.md)
4. [Statement of Applicability](docs/04-controls/01-statement-of-applicability.md) → [Crosswalk](docs/04-controls/02-crosswalk.md) → [Treatment plan](docs/04-controls/03-risk-treatment-plan.md)
5. [NIS2 / CyFun bridge](docs/05-nis2-cyfun-bridge.md) and [decision log](docs/decision-log.md)

## GRC as code

```bash
pip install -r requirements.txt
python scripts/grc.py validate   # consistency and traceability checks
python scripts/grc.py build      # regenerate the docs marked (generated)
python scripts/grc.py check      # what CI runs: validate + fail if docs are stale
```

Examples of what the validator rejects: a residual risk above the appetite, a risk that points to a control marked "not applicable", a kickoff gap that no risk addresses, an applicable control that treats nothing, a treatment action linked to a control that does not treat its risk.

## Key regulatory dates used

| Date | Milestone |
|---|---|
| 17 Jan 2025 | DORA applies |
| 2 Feb 2025 | AI Act prohibitions and AI literacy duty (Art. 4) apply |
| 2 Aug 2026 | AI Act general application, incl. chatbot transparency (Art. 50(1)) |
| 20 Nov 2026 | Revised Consumer Credit Directive (EU) 2023/2225 applies |
| 2 Dec 2026 | Marking of AI-generated content for systems already on the market (Art. 50(2)) |
| **2 Dec 2027** | **AI Act high-risk obligations for Annex III systems, incl. credit scoring** (date set by the Digital Omnibus on AI) |

## Possible extensions

- Option A of decision D1: the bank builds its own model and becomes an AI Act provider (ISO/IEC 42001 A.6 life cycle in depth, conformity assessment, technical documentation).
- A full SoA covering all 93 + 38 Annex A controls.
- Phase 2 of the management system: leadership and policies (clause 5), support and documented information (7), operation (8), internal audit and management review (9), improvement (10).
