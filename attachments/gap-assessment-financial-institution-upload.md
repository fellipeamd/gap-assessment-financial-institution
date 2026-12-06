# Upload bundle: gap-assessment-financial-institution

This single file contains the whole project: 24 files. Each file is a heading with its path, followed by its exact content in a code block.

## Instructions for GitHub Copilot

Create every file listed below in the root of this repository (`gap-assessment-financial-institution`):

1. Use **exactly** the path shown in each `### File:` heading, creating folders as needed (including the hidden folder `.github/workflows/`).
2. Copy the content inside the code block **exactly as written**. Do not summarise, reformat, translate or "improve" anything. Do not include the opening and closing fence lines (the lines of four backticks).
3. If you can run terminal commands, run `pip install -r requirements.txt` and then `python scripts/grc.py check`. If it reports that generated docs are out of date, run `python scripts/grc.py build`, then run the check again.
4. Delete this file (`gap-assessment-financial-institution-upload.md`) from the repository.
5. Commit everything with the message: `Add gap assessment project (phase 1)`.

## File list

1. `README.md`
2. `docs/01-context/01-client-profile.md`
3. `docs/01-context/02-context-and-interested-parties.md`
4. `docs/01-context/03-scope.md`
5. `docs/02-ai-inventory/01-ai-system-inventory.md`
6. `docs/02-ai-inventory/02-ai-act-classification.md`
7. `docs/03-risk/01-risk-methodology.md`
8. `docs/03-risk/02-risk-register.md`
9. `docs/03-risk/03-ai-impact-assessment.md`
10. `docs/04-controls/01-statement-of-applicability.md`
11. `docs/04-controls/02-crosswalk.md`
12. `docs/04-controls/03-risk-treatment-plan.md`
13. `docs/05-nis2-cyfun-bridge.md`
14. `docs/decision-log.md`
15. `data/facts.yaml`
16. `data/ai-systems.yaml`
17. `data/risks.yaml`
18. `data/controls.yaml`
19. `data/treatments.yaml`
20. `data/regulations.yaml`
21. `scripts/grc.py`
22. `.github/workflows/grc.yml`
23. `requirements.txt`
24. `.gitignore`

---

### File: `README.md`

````markdown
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
````

---

### File: `docs/01-context/01-client-profile.md`

````markdown
# 1.1 Client profile: Lowland Credit Bank SA/NV

> **Fictional organisation.** Lowland Credit Bank is invented for a learning and portfolio project. Its size and supervisory profile are typical of a large Belgian bank, but it does not represent any real institution, and the observations below are invented for the exercise.

## Who the client is

| Attribute | Value | Why it matters for GRC |
|---|---|---|
| Legal form and seat | Belgian public limited company (SA/NV), head office in Brussels | Belgian and EU authorities supervise it |
| Licence | Credit institution (bank) | In scope of DORA (Art. 2(1)(a)). Listed in NIS2 too, but DORA takes precedence for banks (*lex specialis*) |
| Supervisor | **European Central Bank**, because the bank is a *significant institution*; day-to-day supervision by a Joint Supervisory Team with the National Bank of Belgium (NBB) | The supervisors who will ask for DORA evidence |
| Size | ~12,000 employees, ~3 million customers, ~€250 bn total assets | Far above every SME threshold: no simplified regimes under DORA or the AI Act |
| Business lines | Universal bank: current accounts, mortgages, consumer loans, credit cards, SME and corporate lending, wealth management | Lends to everyone, but only credit scoring of **natural persons** is high-risk under the AI Act (Annex III, point 5(b)). Hence the focus on consumer credit |
| IT model | Core banking in **two own data centres** (DC1, DC2); analytics and machine learning on a public cloud provider, *CloudCo* (fictional); mobile app and website | Two security models to govern; CloudCo is an ICT third-party provider under DORA |
| Management system maturity | **ISO/IEC 27001 certificate since 2019, but its scope covers only data-centre operations.** DORA ICT risk management framework in place since January 2025. **No AI governance** of any kind | Physical and data-centre controls are already certified; the credit decision process and AI are not. This project covers that gap |

## Governance (three lines model)

| Line | Function | Role in this project |
|---|---|---|
| Management body | Board of Directors, Executive Committee | Ultimately responsible for ICT risk (DORA Art. 5); approves policies and risk appetite |
| 1st line: operations | Business lines (Retail, Corporate) and IT | Run the processes and own their risks. The Head of Retail Lending owns the credit-scoring model |
| 2nd line: oversight | Risk (incl. the CISO and Model Risk Management), Compliance, Legal, Data Protection Officer | Set the rules, monitor risks, challenge the 1st line |
| 3rd line: independent assurance | Internal Audit | Audits and validates the whole system |

## AI systems at a glance

Detailed classification comes in Step 2.

| ID | System | What it does | First impression |
|---|---|---|---|
| AI-01 | **ScoreEngine** | Scores consumer loan and credit card applications and recommends approve, refer or decline | Probably high-risk under the AI Act (Annex III, point 5(b)) |
| AI-02 | FraudGuard | Flags suspicious card transactions in real time | Fraud detection is explicitly excluded from point 5(b) |
| AI-03 | Ask Lowland | Generative-AI assistant in the mobile app and on the website, answering product questions | Transparency duties (AI Act Art. 50) |

## How a consumer loan decision works today (as-is)

```mermaid
flowchart LR
    A[Customer applies in the app] --> B[Loan origination system]
    B --> C[(Customer data<br/>from core banking)]
    B --> D[(Central Individual<br/>Credit Register, NBB)]
    C --> E[ScoreEngine on CloudCo]
    D --> E
    E -->|high score| F[Approved automatically]
    E -->|low score| G[Declined automatically]
    E -->|in between| H[Credit analyst decides]
```

ScoreEngine has been in production since 2023. It will be replaced in **Q1 2028** by *ScoreX*, a model licensed from a vendor rather than built in-house ([decision D1](../decision-log.md#d1-build-or-buy-the-replacement-for-scoreengine-v1)).

## Gaps found in the kickoff interview

Each gap has an ID so it can be traced to a risk (Step 3), a control (Step 4) and an action. They are grouped by theme.

### Customers and AI decisions

| ID | What we observed | Why it is a problem | Rule it touches |
|---|---|---|---|
| F-01 | About **15% of loan applications are declined by the model alone**, and customers have **no way to ask a person to review** the decision | A machine can say "no" with no appeal to a human | Consumer Credit Directive (EU) 2023/2225, applies since 20 Nov 2026; GDPR Art. 22; AI Act human oversight (Art. 14, 26) |
| F-02 | Rejection letters only say *"Your application does not meet our criteria."* | The customer cannot understand or contest the decision | Same as F-01, plus the AI Act right to explanation (Art. 86) |
| F-03 | The model was validated once a year, and **nobody checks between validations** whether it is becoming inaccurate or unfair | Errors or bias can go unnoticed for up to 12 months | ISO/IEC 42001 (monitoring AI in operation); AI Act deployer monitoring (Art. 26(5)) |

### People and governance

| ID | What we observed | Why it is a problem | Rule it touches |
|---|---|---|---|
| F-04 | Credit analysts, who are supposed to check the model, have **never been trained on AI** | They tend to accept whatever the model says: human oversight exists only on paper | AI Act AI literacy (Art. 4), **applies since Feb 2025** |
| F-05 | The bank has **no AI policy and no list of its AI systems** | It cannot show a supervisor what AI it uses or who is responsible | ISO/IEC 42001 (AI policy, roles, inventory) |

### Security and data

| ID | What we observed | Why it is a problem | Rule it touches |
|---|---|---|---|
| F-06 | Data scientists **copy real customer data to their laptops** to train models | A lost or stolen laptop means a data breach; the training data can be altered without anyone noticing | ISO/IEC 27001 (endpoint security, separation of environments, data masking); GDPR |
| F-07 | Logs of each credit decision are **deleted after 90 days** | The bank cannot explain a decision when a customer complains four months later | ISO/IEC 27001 (logging); AI Act log retention for deployers, at least six months (Art. 26(6)) |
| F-08 | The incident process covers outages and cyberattacks but **not AI problems** such as a model that suddenly rejects one group of customers | AI incidents are not detected, escalated or reported | DORA incident management (Art. 17–19); ISO/IEC 27001 (incident management) |

### Suppliers

| ID | What we observed | Why it is a problem | Rule it touches |
|---|---|---|---|
| F-09 | The contract with CloudCo (2021) has **no audit rights and no exit plan** | The bank cannot check CloudCo or leave it safely if something goes wrong | DORA mandatory contract clauses (Art. 30) and exit strategies (Art. 28(8)) |

## 🎓 Key takeaways

- A GRC engagement starts with **observations**, not with a standard. Each gap becomes a risk, then a control, then an action.
- A good gap states **what was observed**, **why it is a problem** and **which rule it touches**: it is not an opinion ("security is weak") or a solution ("buy a tool").
- The bank's **size and licence** decide which regimes apply before any control is discussed. Being large rules out simplified regimes; being a bank brings DORA instead of NIS2.
- An existing ISO 27001 certificate does not cover everything: always read its **scope**.
````

---

### File: `docs/01-context/02-context-and-interested-parties.md`

````markdown
# 1.2 Context and interested parties

**Covers:** ISO/IEC 27001 and ISO/IEC 42001, clauses 4.1 (context of the organisation) and 4.2 (interested parties). Because both standards use the same Harmonized Structure, one analysis serves both management systems. The *Applies to* column shows where each item lands: **ISMS** (information security), **AIMS** (AI) or **Both**.

## 4.1 Issues that affect the management systems

Clause 4.1 asks: what is going on inside and outside the bank that could help or stop the ISMS and AIMS achieving their goals? These issues come back later as causes in the risk register (Step 3).

| ID | Issue | Type | Applies to | Effect |
|---|---|---|---|---|
| I-01 | Dense EU regulatory calendar: DORA applies since 17 Jan 2025, the revised Consumer Credit Directive since 20 Nov 2026, AI Act high-risk obligations from 2 Dec 2027 | External | Both | Fixed deadlines drive priorities; the management system must produce evidence a supervisor can read |
| I-02 | Supervisors focus on ICT third-party and cloud concentration risk | External | ISMS | The CloudCo dependency needs DORA contract clauses and an exit plan |
| I-03 | Threats to banks: ransomware, account takeover, supply-chain attacks | External | ISMS | Availability and integrity of the credit process |
| I-04 | AI-specific threats: training-data poisoning, model evasion, model extraction | External | Both | Security controls must extend to models and training data |
| I-05 | Public and political concern about biased automated credit decisions | External | AIMS | Reputational and legal exposure; drives fairness testing and explanations |
| I-06 | Digital competitors approve loans in minutes | External | AIMS | Business pressure to automate more, which can work against human oversight |
| I-07 | Hybrid IT: core banking in two own data centres, machine learning on a public cloud | Internal | ISMS | Two security models to govern; customer data crosses the boundary |
| I-08 | AI know-how concentrated in a small team: about 40 data scientists for the whole bank, 6 of them on ScoreEngine | Internal | AIMS | Key-person dependency; model knowledge is not shared with the business |
| I-09 | ISO/IEC 27001 certificate covers only data-centre operations; no AI governance exists | Internal | Both | Physical and infrastructure controls are mature; the credit process and AI start almost from zero |
| I-10 | Established three-lines model with an independent Model Risk Management team | Internal | AIMS | A strength: model validation can be reused as AI testing evidence |
| I-11 | Climate change: DC1 lies in a flood-prone area and both data centres face higher cooling and energy costs during heatwaves | External | ISMS | **Relevant.** Handled by the data-centre business continuity plan under the existing certificate; DC2 and the CloudCo region give geographic diversity. Reviewed yearly. |
| I-12 | Large organisation with many channels (app, website, branches) and business lines | Internal | AIMS | AI use can spread across departments without anyone keeping a central list |

## 4.2 Interested parties and their requirements

Clause 4.2 asks: who has a stake in these systems, what do they require, and which of those requirements will the management system address? A requirement that comes from a law becomes a **compliance obligation**; others are expectations the bank chooses to meet.

| ID | Interested party | Relevant requirements | Source | Applies to |
|---|---|---|---|---|
| P-01 | European Central Bank and National Bank of Belgium (Joint Supervisory Team) | ICT risk management framework, major incident classification and reporting, resilience testing, register of information on ICT third parties, contract clauses | DORA Arts. 5–30 | ISMS |
| P-02 | Financial supervisor acting as AI Act market surveillance authority for banks | For AI used by financial institutions in direct connection with financial services, AI Act supervision sits with the financial supervisor (AI Act Art. 74(6)). *Belgian designation to be verified.* | AI Act | AIMS |
| P-03 | Belgian Data Protection Authority | Lawful processing, safeguards for automated decisions, DPIA | GDPR Arts. 22, 35 | Both |
| P-04 | Loan applicants (the people the AI scores) | Fair, non-discriminatory decisions; to be told a high-risk AI system is used; a clear explanation; the right to ask for human intervention, express their view and request a review | Consumer Credit Directive (EU) 2023/2225, Art. 18; AI Act Arts. 26(11), 86; GDPR Art. 22 | Both |
| P-05 | Existing customers | Confidentiality of their data, availability of the app and lending services | Contract, GDPR | ISMS |
| P-06 | Board of Directors and Executive Committee | Ultimate responsibility for ICT risk; a clear risk appetite; reliable reporting | DORA Art. 5 | Both |
| P-07 | Credit analysts | Training and authority to overrule the model; usable explanations | AI Act Arts. 4, 14, 26(2) | AIMS |
| P-08 | Data scientists | Clear lifecycle rules; secure access to training data | Internal | Both |
| P-09 | CloudCo (cloud provider) | Contract terms, shared-responsibility model | Contract; DORA Art. 30 | ISMS |
| P-10 | Credit data sources (Central Individual Credit Register run by the NBB, other data providers) | Use the data only for the permitted purpose; data quality | Belgian consumer credit law; contracts | Both |
| P-11 | Internal Audit, external auditor, ISO certification body | Evidence that controls exist and work | DORA Art. 6(6); ISO certification rules | Both |
| P-12 | European Banking Authority (guidelines applied through the ECB and NBB) | Governance and validation of automated models used to assess creditworthiness | EBA Guidelines on loan origination and monitoring (EBA/GL/2020/06) | AIMS |
| P-13 | Ombudsfin (Belgian financial services ombudsman) and consumer organisations | Fair complaint handling; evidence to review disputed credit decisions | Out-of-court dispute resolution | AIMS |

## Requirements considered but not applicable

Recording *why* something does not apply is as important as listing what does: it is one of the first things an auditor asks about.

| Requirement | Why it does not apply here |
|---|---|
| NIS2 Directive (EU) 2022/2555, risk management and incident reporting | Banks are listed in NIS2, but NIS2 Art. 4 hands risk management, incident reporting and supervision to DORA, the sector-specific law (*lex specialis*). Only the NIS2 registration duty may remain. |
| DORA simplified ICT risk framework (Art. 16) | Reserved for certain smaller non-bank financial entities; a bank applies the full framework |
| SME relief in the AI Act and other EU laws | The bank is far above the EU SME thresholds (fewer than 250 staff and turnover up to €50 m or balance sheet up to €43 m) |
| AI Act rules for high-risk AI in regulated products (Annex I, from 2 Aug 2028) | ScoreEngine is a stand-alone Annex III system, not a safety component of a product |

## Why some cells say ISMS, AIMS or Both

- **P-04 loan applicants → Both.** A biased or unexplained decision is an AI problem (AIMS), but the applicant's data must also stay confidential and correct (ISMS).
- **P-05 existing customers → ISMS.** Their expectations are about confidentiality and availability, not about how the AI decides.
- **P-08 data scientists → Both.** They need lifecycle rules (AIMS) and secure, least-privilege access to data (ISMS). See gap F-06.

## 🎓 Key takeaways

- Clauses 4.1 and 4.2 are shared by both standards: one analysis, tagged ISMS / AIMS / Both, avoids two inconsistent versions.
- A requirement becomes a **compliance obligation** only when it is binding. Obligations feed the obligations register (control `27001-5.31`).
- Write down what does **not** apply and why (NIS2, DORA Art. 16, SME relief, AI Act Annex I). Auditors ask.
- ISO/IEC 27001 Amendment 1:2024 makes climate change an explicit question in clause 4.1. "Relevant" or "not relevant" are both acceptable, but only with a reason.
````

---

### File: `docs/01-context/03-scope.md`

````markdown
# 1.3 Scope of the integrated management system

**Covers:** ISO/IEC 27001 and ISO/IEC 42001, clause 4.3 (scope), plus ISO/IEC 42001 clause 4.1 (the organisation's role with respect to AI systems).

The scope draws the boundary of the management system: which processes, systems, locations and people the ISMS and AIMS govern. It must take into account the issues in 4.1, the requirements in 4.2, and the **interfaces and dependencies** between what is inside and what is outside.

## Scope statement

> The integrated information security and AI management system of Lowland Credit Bank SA/NV covers the **consumer credit decisioning service**: the development, validation, operation, monitoring and human oversight of the ScoreEngine AI credit-scoring system and its planned replacement ScoreX, and the processes, information, applications and people that support consumer loan and credit card decisions, at the Brussels head office and in the bank's environment at CloudCo (EU region). Hosting in the bank's data centres is provided by data-centre operations, already certified to ISO/IEC 27001.

## In scope

| Category | Items |
|---|---|
| Processes | Credit application intake; credit scoring and decisioning; credit analyst review and override; model development and retraining; model validation (MRM); model monitoring; related application operations (change, access, logging, incident management) |
| Information | Application data; customer and account data from core banking; Central Individual Credit Register results; training and validation datasets; model artefacts; decision logs |
| ICT systems (application layer) | ScoreEngine v1; ScoreX integration (from 2027); loan origination system (hosted in DC1 and DC2); data pipelines and feature store on CloudCo; secure analytics workspace for model work (see D2); interfaces to core banking and the credit register |
| Locations | Brussels head office (credit operations, Data & AI team); CloudCo EU region; FinModel SaaS EU region (as a supplier, through contract). DC1 and DC2 are a dependency, see below |
| People and roles | Head of Retail Lending (system owner); ScoreEngine data scientists; credit analysts; application support; MRM; CISO; DPO |

## Out of scope (with justification)

| Item | Justification |
|---|---|
| FraudGuard (AI-02) and Ask Lowland (AI-03) | Excluded from this first slice to keep it small. Both stay in the AI inventory (Step 2) so their AI Act obligations are still tracked. Candidates for the next scope extension. |
| Mortgage, SME and corporate lending | Separate processes not served by ScoreEngine. Corporate credit scoring is not high-risk under the AI Act; mortgages are a candidate for the next scope extension. |
| Branch network, payments, wealth management and other business lines | Not part of the credit decisioning service. Covered by the bank-wide DORA ICT risk management framework. |

## Interfaces and dependencies

Things outside the scope that the scope relies on. Each one needs an owner and an agreement (formal or internal) so the boundary does not leak.

| Dependency | Provided by | What the scope relies on |
|---|---|---|
| Data-centre operations (DC1, DC2) | Group IT Infrastructure, **already certified to ISO/IEC 27001** | Physical security, hosting, network and backup for the loan origination system and core banking. These controls are reused, not redone. |
| Security monitoring (SOC) | Group IT Security, outside the scope | Detection and alerting for in-scope systems |
| HR processes | HR | Screening, onboarding, training records, leavers |
| Procurement | Procurement | Contracting and DORA clauses for CloudCo and any AI vendor |
| Data protection | DPO | DPIA, data subject requests, GDPR Art. 22 safeguards |
| Cloud infrastructure | CloudCo (ICT third-party provider) | Hosting of the ML platform under the shared-responsibility model |
| Scoring model as a service | FinModel Ltd (AI provider and ICT third-party provider) | Provider obligations under the AI Act; availability of the scoring API |

## ⚠️ Certification scope is not regulatory scope

This is the most common misunderstanding in GRC work, so it gets its own section.

- **ISO scope is chosen.** The bank may certify a narrow ISMS and AIMS covering only the credit decisioning service. That is legitimate.
- **DORA scope is not chosen.** DORA requires an ICT risk management framework covering the **whole** bank. A narrow ISO certificate is evidence for part of it, never a substitute.
- **AI Act scope is per AI system.** Obligations attach to each system according to its risk class and the bank's role, regardless of the ISO scope. That is why FraudGuard and Ask Lowland stay in the inventory even though they are out of the ISO scope.
- **Existing certificates are building blocks.** The bank's current ISO/IEC 27001 certificate covers data-centre operations only. This project extends certification to the credit decisioning service and adds an AIMS; what is already certified (e.g. physical security of the data centres) is reused through the dependency above.

## AI roles (ISO/IEC 42001 clause 4.1)

ISO/IEC 42001 requires the bank to determine its role for each AI system, such as AI provider, AI producer, AI customer or AI user. The AI Act has its own roles, mainly **provider** (develops the system or has it developed and places it on the market or puts it into service under its own name) and **deployer** (uses it under its own authority). For ScoreEngine v1, built in-house and used in-house, the bank is both. For its replacement it depends on decision D1.

### D1: Build or buy the replacement for ScoreEngine v1?

| | Option A: build v2 in-house | Option B: license *ScoreX* from a vendor |
|---|---|---|
| AI Act role | **Provider and deployer** | **Deployer only**, unless the bank puts its own name on the system, substantially modifies it or changes its intended purpose (Art. 25), which would make it the provider |
| Main AI Act duties | Provider requirements (risk management, data governance, technical documentation, logging, transparency to deployers, human oversight design, accuracy and cybersecurity: Arts. 9–15), quality management system (Art. 17), conformity assessment by internal control (Art. 43(2)), EU database registration (Art. 49), post-market monitoring and serious incident reporting (Arts. 72–73), **plus** all deployer duties | Deployer duties: use according to the provider's instructions, competent human oversight, relevant input data, monitoring, keeping logs for at least six months, informing applicants (Art. 26); fundamental rights impact assessment (Art. 27); explanations on request (Art. 86) |
| Banking shortcut | For banks, the AI Act's quality management system duty is largely met through existing internal governance rules under EU financial services law, except risk management, post-market monitoring and serious incident reporting (Art. 17(4)) | Several deployer duties (monitoring, log retention) can also be met through financial-services governance (Art. 26(5) and (6)) |
| ISO/IEC 42001 focus | The AI system lifecycle controls (Annex A.6) and data controls (A.7) become central | Third-party and customer relationship controls (A.10) become central |
| DORA focus | Internal ICT risk; CloudCo still a third party | The vendor becomes an ICT third-party provider supporting a critical or important function: contract clauses (Art. 30), register of information (Art. 28(3)), exit strategy |
| Effort for this project | Larger: more AI Act and ISO 42001 depth | Smaller: shows the DORA ↔ AI Act ↔ supplier-control overlap |

Applies in both options: ScoreEngine profiles natural persons, so it is always high-risk and the Art. 6(3) "not significant risk" exemption cannot be used. The bank, as deployer of a point 5(b) system, must carry out a fundamental rights impact assessment (Art. 27).

**Decision: Option B, license ScoreX.** The bank becomes a deployer of a high-risk system. This keeps the slice small and shows the most valuable overlap for a bank: DORA third-party risk, AI Act deployer duties and the supplier controls of both ISO standards. Option A stays a possible extension of the project. Full record: [decision log](../decision-log.md).

## The laptop leak (gap F-06)

Data scientists copy production data to their laptops, and laptops are not in the scope. That is a **leak in the boundary**: in-scope information sits on out-of-scope assets with no controls from this management system. There are two clean ways out: bring the laptops into scope, or stop the data from leaving the scope. Decision D2 chooses the second: model work moves to a secure analytics workspace inside the scope, and local copies are blocked (treatment T-07, risk R-07).

## 🎓 Key takeaways

- A good scope statement lets an auditor decide, for any server or person, whether it is in or out.
- Interfaces and dependencies are part of the scope: each needs an owner and an agreement.
- ISO scope is chosen; DORA scope is the whole entity; AI Act scope is per AI system.
- The AI Act role (provider or deployer) is a design decision with large compliance consequences. Make it explicitly and record it.
````

---

### File: `docs/02-ai-inventory/01-ai-system-inventory.md`

````markdown
# 2.1 AI system inventory

<!-- GENERATED by scripts/grc.py from data/*.yaml. Edit the YAML, not this file. -->

**Covers:** ISO/IEC 42001 clause 4.1 (roles) and Annex A.4 (documenting AI resources); feeds the DORA ICT asset inventory (Art. 8). Classification reasoning: [02-ai-act-classification.md](02-ai-act-classification.md).

| ID | System | Status | AI Act class | Bank's AI Act role | In ISO scope |
|---|---|---|---|---|---|
| AI-01 | **ScoreEngine v1** | In production since 2023. Retirement planned for Q1 2028 when AI-04 goes live. | High-risk (Annex III, point 5(b)) | Provider and deployer | Yes |
| AI-02 | **FraudGuard** | In production since 2022 | Minimal risk (fraud detection is excluded from Annex III, point 5(b)) | Provider and deployer | No |
| AI-03 | **Ask Lowland** | Live since 2025 | Limited risk (transparency obligations, Art. 50) | Provider of the chatbot system (built under the bank's name); downstream user of LLMCo's general-purpose model | No |
| AI-04 | **ScoreX (replaces ScoreEngine v1)** | Planned go-live Q1 2028 (decision D1) | High-risk (Annex III, point 5(b)) | Deployer | Yes |

## AI-01 — ScoreEngine v1

| Field | Value |
|---|---|
| Purpose | Scores consumer loan and credit card applications (0 to 1,000) and recommends approve, refer or decline. |
| Business owner | Head of Retail Lending |
| Technical owner | Head of Data & AI |
| Technique | Gradient-boosted decision trees, built in-house |
| Inputs | Application form, core banking account history, Central Individual Credit Register result |
| Effect of the output | Auto-approve (score 720 or more and loan up to EUR 15k), auto-decline (score below 480), otherwise referral to a credit analyst |
| Affected persons | Consumer credit applicants (natural persons) |
| Hosting | Bank environment at CloudCo, EU region |
| ICT third parties | CloudCo |
| AI Act notes | Put into service before 2 Dec 2027, so the high-risk requirements apply only if it is significantly changed after that date (Art. 111(2)). Controlled by the change gate LCB-REG-06. |

## AI-02 — FraudGuard

| Field | Value |
|---|---|
| Purpose | Flags suspicious card transactions in real time for the fraud team. |
| Business owner | Head of Payments |
| Technical owner | Head of Data & AI |
| Technique | Anomaly detection plus supervised classifier, built in-house |
| Inputs | Card transaction stream, device and merchant data |
| Effect of the output | Holds a transaction and alerts an analyst; the customer is contacted before any block becomes final |
| Affected persons | Cardholders |
| Hosting | On premises, DC1 and DC2 |
| ICT third parties | — |
| AI Act notes | Only the AI literacy duty (Art. 4) applies. Still covered by the bank-wide DORA framework and GDPR. |

## AI-03 — Ask Lowland

| Field | Value |
|---|---|
| Purpose | Generative-AI assistant in the mobile app and on the website, answering general product questions. |
| Business owner | Head of Digital Channels |
| Technical owner | Head of Digital Channels |
| Technique | Retrieval-augmented generation on a third-party general-purpose AI model (LLMCo, fictional) via API |
| Inputs | User questions, public product pages |
| Effect of the output | Informational answers only. It must not assess eligibility or creditworthiness. |
| Affected persons | App users and website visitors |
| Hosting | LLMCo API (EU) plus the bank's app and web platform |
| ICT third parties | LLMCo |
| AI Act notes | People must be told they are talking to an AI (Art. 50(1), applies since 2 Aug 2026). Machine-readable marking of generated content (Art. 50(2)) applies by 2 Dec 2026 for systems already on the market. If it ever started pre-assessing creditworthiness it would become high-risk. |

## AI-04 — ScoreX (replaces ScoreEngine v1)

| Field | Value |
|---|---|
| Purpose | Same intended purpose as AI-01; the vendor's model scores applications and returns a score plus reason codes. |
| Business owner | Head of Retail Lending |
| Technical owner | Head of Data & AI (integration and monitoring) |
| Technique | Vendor machine-learning model delivered as a SaaS API by FinModel Ltd (Dublin, fictional) |
| Inputs | Same as AI-01, sent to the vendor API |
| Effect of the output | Same decision bands as AI-01, recalibrated during acceptance testing |
| Affected persons | Consumer credit applicants (natural persons) |
| Hosting | FinModel SaaS, EU region |
| ICT third parties | FinModel |
| AI Act notes | The bank becomes a provider if it rebrands the system, substantially modifies it or changes its intended purpose (Art. 25(1)). Decision D3 - comply fully at go-live even if transitional relief might be argued. |
````

---

### File: `docs/02-ai-inventory/02-ai-act-classification.md`

````markdown
# 2.2 EU AI Act classification

**Covers:** EU AI Act (Regulation (EU) 2024/1689 as amended by the Digital Omnibus on AI) risk classification and role determination for each system in the [AI inventory](01-ai-system-inventory.md); ISO/IEC 42001 clause 4.1 (roles).

## The method: five questions per system

```mermaid
flowchart TD
    Q1{"1. Is it an AI system?<br/>(Art. 3(1))"} -->|No| OUT[Outside the AI Act]
    Q1 -->|Yes| Q2{"2. Is it a prohibited<br/>practice? (Art. 5)"}
    Q2 -->|Yes| BAN[Stop: prohibited]
    Q2 -->|No| Q3{"3. Is it high-risk?<br/>(Art. 6, Annexes I and III)"}
    Q3 -->|Yes| HR[High-risk obligations]
    Q3 -->|No| Q4{"4. Transparency duty?<br/>(Art. 50)"}
    Q4 -->|Yes| LR[Limited risk: transparency]
    Q4 -->|No| MR[Minimal risk]
    HR --> Q5{"5. What is the bank's role?<br/>provider / deployer (Arts. 3, 25)"}
    LR --> Q5
    MR --> Q5
```

AI literacy (Art. 4) applies to every AI system the bank provides or deploys, whatever its risk class.

## Results

| Question | AI-01 ScoreEngine v1 | AI-02 FraudGuard | AI-03 Ask Lowland | AI-04 ScoreX |
|---|---|---|---|---|
| 1. AI system? | Yes, machine-learning model inferring scores from data | Yes | Yes, built on a general-purpose AI model | Yes |
| 2. Prohibited? | No (see note on social scoring) | No | No | No |
| 3. High-risk? | **Yes**: creditworthiness of natural persons, Annex III point 5(b) | **No**: fraud detection is explicitly carved out of point 5(b) | No | **Yes**: Annex III point 5(b) |
| Can the Art. 6(3) exemption be used? | **No**: it profiles natural persons, so it is always high-risk | n/a | n/a | **No**, same reason |
| 4. Transparency duty? | Covered by high-risk duties | No | **Yes**: tell users they talk to an AI (Art. 50(1)); assess marking of generated content (Art. 50(2)) | Covered by high-risk duties |
| 5. Bank's role | Provider and deployer | Provider and deployer | Provider of the chatbot system | **Deployer** (decision D1) |
| **Class** | High-risk, but under the transitional rule | Minimal risk | Limited risk | **High-risk** |

### Notes that matter

- **Credit scoring is not social scoring, unless it uses the wrong data.** The prohibition in Art. 5 targets scoring people on their social behaviour or personal characteristics with detrimental treatment in unrelated contexts. Using social-media activity or unrelated behavioural data to price credit would move toward that line. The bank's data list (application, account history, credit register) stays well clear; control `42001-A.4.3` keeps it documented.
- **Profiling closes the exemption.** Art. 6(3) lets some Annex III systems escape high-risk status if they pose no significant risk, but never when they profile natural persons. A credit score is profiling by definition.
- **ScoreEngine v1 and the transitional rule.** v1 was put into service long before 2 Dec 2027. Under Art. 111(2) the high-risk requirements apply to it only if it is significantly changed after that date. Because v1 retires in Q1 2028, the bank freezes it (control `LCB-REG-06`, risk R-12) rather than bringing it into full compliance.
- **The chatbot must stay a chatbot.** If Ask Lowland began telling app users or website visitors whether they would qualify for a loan, it would start evaluating creditworthiness and could become high-risk. Its intended purpose is written down in the inventory for that reason.

## What changes over time: the obligations calendar

| Obligation | Applies to | Legal basis | Date | Status on 5 Dec 2026 |
|---|---|---|---|---|
| AI literacy measures for staff | All four systems | Art. 4 (softened by the Omnibus to "take measures to support") | 2 Feb 2025 | **Applies now; gap** (F-04) |
| No prohibited practices | All | Art. 5 | 2 Feb 2025 | Applies; no issue found |
| Disclose that users are talking to an AI | AI-03 | Art. 50(1) | 2 Aug 2026 | Applies now; outside the ISO slice, tracked here |
| Machine-readable marking of generated content (systems already on the market) | AI-03 | Art. 50(2) | 2 Dec 2026 | **Due now: verify** |
| Deployer duties: use per instructions, competent human oversight, relevant input data, monitoring, logs kept ≥ 6 months, inform applicants | AI-04 | Art. 26 | 2 Dec 2027 | Prepare before go-live (P2 actions) |
| Fundamental rights impact assessment before first use, results notified to the market surveillance authority | AI-04 | Art. 27 | Before first use (Q1 2028) | Draft: [03-ai-impact-assessment.md](../03-risk/03-ai-impact-assessment.md) |
| Explanation of individual decisions on request | AI-04 | Art. 86 | 2 Dec 2027 | Already largely required by consumer credit law and GDPR |
| Provider duties (risk management, data governance, documentation, conformity assessment, registration) | FinModel for AI-04 | Arts. 9–17, 43, 49 | 2 Dec 2027 | Bank checks the evidence (control `LCB-REG-05`) |

## Deployer duties for ScoreX, mapped to the management system

| AI Act duty (deployer) | Where it lives in the IMS |
|---|---|
| Use in line with the provider's instructions (Art. 26(1)) | `42001-A.9.4`, `LCB-REG-05`, `42001-A.6.2.5` |
| Human oversight by competent, trained people with authority (Art. 26(2)) | `42001-A.3.2`, `42001-A.4.6`, `42001-A.9.2` |
| Input data relevant and representative (Art. 26(4)) | `42001-A.4.3`, `42001-A.7.4` |
| Monitor operation; inform provider and suspend if risk; report serious incidents (Art. 26(5)) | `42001-A.6.2.6`, `27001-8.16`, `42001-A.8.4`, `27001-5.24` |
| Keep automatically generated logs for at least six months (Art. 26(6)) | `42001-A.6.2.8`, `27001-8.15`, `27001-5.33` |
| Use provider information for the DPIA (Art. 26(9)) | `27001-5.34`, `42001-A.5.2` |
| Inform applicants that a high-risk AI system is used (Art. 26(11)) | `42001-A.8.5`, `LCB-REG-04` |
| Fundamental rights impact assessment (Art. 27) | `42001-A.5.2`–`A.5.5`, `LCB-REG-03` |
| Explanation on request (Art. 86) | `42001-A.8.5`, `LCB-REG-04` |

For banks, the monitoring duty (Art. 26(5)) and the log-keeping duty (Art. 26(6)) can be met through the internal governance and documentation rules the bank already follows under EU financial services law. The management system therefore extends the existing model risk and record-keeping processes instead of creating parallel ones.

## 🎓 Key takeaways

- Classify **per system and per role**: the same bank is a provider for three systems and only a deployer for the fourth.
- In finance, read Annex III point 5(b) with its carve-out: credit scoring is high-risk, fraud detection is not.
- Dates now come from the AI Act **as amended by the Digital Omnibus on AI**: Annex III high-risk duties from 2 Dec 2027.
- Some duties already apply (AI literacy, chatbot transparency). "The AI Act starts in 2027" is a dangerous simplification.
````

---

### File: `docs/03-risk/01-risk-methodology.md`

````markdown
# 3.1 Risk assessment methodology

**Covers:** ISO/IEC 27001 clause 6.1.2 (information security risk assessment), ISO/IEC 42001 clauses 6.1.2 (AI risk assessment) and 6.1.4 (AI system impact assessment); DORA Art. 6 (ICT risk management framework, risk tolerance) and Art. 8 (identification and risk assessment).

## One method, two management systems

The bank uses **one** method and **one** register for information security and AI risks. Each risk is tagged `ISMS`, `AIMS` or `Both`. This avoids two teams scoring the same scenario differently, and lets the same treatment action close several obligations.

| Requirement | What it adds to the method |
|---|---|
| ISO/IEC 27001 | Risks to confidentiality, integrity and availability; a named risk owner for each risk |
| ISO/IEC 42001 | Risks specific to AI (fairness, transparency, robustness, accountability); risks to individuals and society through the impact assessment |
| DORA | Approved ICT risk tolerance; review at least yearly and after major ICT incidents; a risk assessment upon each major change |
| EU AI Act | Fundamental rights impact assessment for ScoreX (Art. 27), reused as input via the "harm to individuals" impact scale |

## Scales

### Likelihood

| Score | Label | Guide |
|---|---|---|
| 1 | Rare | Less than once in 10 years |
| 2 | Unlikely | Once in 5 to 10 years |
| 3 | Possible | Once in 1 to 5 years |
| 4 | Likely | About once a year |
| 5 | Almost certain | Several times a year, or already happening (e.g. a known non-compliance) |

### Impact

Score each dimension and keep the **highest**. Financial thresholds are set for a bank of this size (~€250 bn total assets); a smaller client would use lower amounts. Record which dimension drove the score (`impact_driver` in `data/risks.yaml`).

| Score | Financial | Regulatory | Harm to individuals | Operational (credit service down) | Reputation |
|---|---|---|---|---|---|
| 1 | < €1 m | No breach | Negligible | < 1 hour | None |
| 2 | €1 m – €5 m | Minor observation | Few people, easily reversed | < 4 hours | Local, short-lived |
| 3 | €5 m – €25 m | Formal supervisory finding | A group of people, reversible with effort | < 1 day | National media, short-lived |
| 4 | €25 m – €100 m | Sanction or imposed remediation plan | Many people, or a discriminatory outcome for a protected group | 1 – 3 days | Sustained national media |
| 5 | > €100 m | Severe measures affecting the licence or business model | Severe, irreversible or systemic harm | > 3 days | Lasting loss of customer trust |

"Harm to individuals" is the dimension that ISO/IEC 42001 and the AI Act add. It means harm to the people the AI scores, not to the bank.

### Risk score and bands

`score = likelihood × impact`

| Score | Band | Meaning |
|---|---|---|
| 20 – 25 | **Critical** | Never acceptable. Immediate treatment, reported to the Executive Committee. |
| 10 – 16 | **High** | Treatment required; acceptance only by the Executive Committee, time-limited |
| 5 – 9 | **Medium** | Acceptable after treatment; risk owner monitors |
| 1 – 4 | **Low** | Acceptable |

## Risk appetite (DORA "risk tolerance")

For the credit decisioning service, the Executive Committee has approved: **residual score ≤ 9**. Any residual risk above 9 must be formally accepted by the Executive Committee with an expiry date. `scripts/grc.py` enforces this rule: the build fails if a residual score exceeds 9 without a recorded acceptance.

## Process

1. **Identify** scenarios from the kickoff gaps (F-xx), the context issues (I-xx) and the impact assessment.
2. **Analyse** inherent risk: likelihood and impact as if no specific control were in place.
3. **Evaluate** against the bands and the appetite.
4. **Treat**: choose reduce, avoid, transfer or accept; select controls (the SoA); plan actions with owner and due date.
5. **Estimate residual risk** assuming the planned actions are completed. Re-score when they are actually done.
6. **Review** at least yearly, after a major ICT-related incident, before a major change (e.g. ScoreX go-live), and when the impact assessment is updated.

## Roles

| Role | Responsibility |
|---|---|
| Risk owner (1st line) | Accepts the scoring, owns treatment actions |
| CISO and Chief Risk Officer (2nd line) | Own the method; challenge scores; report to the Executive Committee |
| Model Risk Management (2nd line) | Challenges AI-specific risks and residual scores |
| Internal Audit (3rd line) | Tests that the method is applied |

## 🎓 Key takeaways

- One register for ISMS and AIMS. Tag the domain, don't split the process.
- "Harm to individuals" turns an IT risk method into an AI risk method.
- A risk appetite only works if something checks it: here the CI pipeline does.
````

---

### File: `docs/03-risk/02-risk-register.md`

````markdown
# 3.2 Risk register

<!-- GENERATED by scripts/grc.py from data/*.yaml. Edit the YAML, not this file. -->

**Covers:** ISO/IEC 27001 and ISO/IEC 42001 clauses 6.1.2 (risk assessment) and 8.2; DORA Arts. 6 and 8. Method and scales: [01-risk-methodology.md](01-risk-methodology.md). Risk appetite: residual score ≤ 9.

## Summary

| Band | Inherent (before treatment) | Residual (after planned treatment) |
|---|---|---|
| Critical | 1 | 0 |
| High | 9 | 0 |
| Medium | 2 | 9 |
| Low | 0 | 3 |
| **Total** | 12 | 12 |

## Heat maps

Likelihood (L) runs left to right, impact top to bottom.

**Inherent**

|  | L1 | L2 | L3 | L4 | L5 |
|---|---|---|---|---|---|
| **Impact 5** |   |   | R-06 |   |   |
| **Impact 4** |   | R-12 | R-08 | R-03 R-05 R-07 R-10 | R-01 |
| **Impact 3** |   |   | R-11 | R-04 R-09 | R-02 |
| **Impact 2** |   |   |   |   |   |
| **Impact 1** |   |   |   |   |   |

**Residual**

|  | L1 | L2 | L3 | L4 | L5 |
|---|---|---|---|---|---|
| **Impact 5** |   |   |   |   |   |
| **Impact 4** | R-12 | R-03 R-06 |   |   |   |
| **Impact 3** | R-04 | R-01 R-02 R-05 R-07 R-08 R-10 R-11 |   |   |   |
| **Impact 2** |   | R-09 |   |   |   |
| **Impact 1** |   |   |   |   |   |

## Register

| ID | Risk | Domain | Owner | Inherent | Treatment | Residual | Gaps |
|---|---|---|---|---|---|---|---|
| R-01 | Applicants cannot get an effective human review of automated declines | AIMS | Head of Retail Lending | 5×4 = **20** Critical | reduce | 2×3 = **6** Medium | F-01, F-04 |
| R-02 | Rejected applicants receive no meaningful explanation | AIMS | Head of Retail Lending | 5×3 = **15** High | reduce | 2×3 = **6** Medium | F-02 |
| R-03 | Model drift or emerging bias goes undetected between validations | AIMS | Head of Data & AI | 4×4 = **16** High | reduce | 2×4 = **8** Medium | F-03 |
| R-04 | Decision logs are too short-lived to reconstruct credit decisions | Both | Head of IT Operations | 4×3 = **12** High | reduce | 1×3 = **3** Low | F-07 |
| R-05 | CloudCo contract lacks DORA mandatory clauses | ISMS | Chief Information Officer | 4×4 = **16** High | reduce | 2×3 = **6** Medium | F-09 |
| R-06 | ScoreX is onboarded without adequate AI Act and DORA due diligence | Both | Head of Retail Lending | 3×5 = **15** High | reduce | 2×4 = **8** Medium | — |
| R-07 | Production customer data on laptops is leaked or training data is tampered with | Both | Head of Data & AI | 4×4 = **16** High | reduce | 2×3 = **6** Medium | F-06 |
| R-08 | AI incidents are not detected, classified or reported in time | Both | Chief Information Security Officer | 3×4 = **12** High | reduce | 2×3 = **6** Medium | F-08 |
| R-09 | Credit analysts rubber-stamp model recommendations (automation bias) | AIMS | Head of Retail Lending | 4×3 = **12** High | reduce | 2×2 = **4** Low | F-04 |
| R-10 | No AI governance framework, so compliance cannot be demonstrated | AIMS | Chief Risk Officer | 4×4 = **16** High | reduce | 2×3 = **6** Medium | F-05 |
| R-11 | Outage at CloudCo or FinModel stops credit decisions | ISMS | Chief Information Officer | 3×3 = **9** Medium | reduce | 2×3 = **6** Medium | — |
| R-12 | A change to ScoreEngine v1 after 2 Dec 2027 triggers all high-risk obligations | AIMS | Head of Data & AI | 2×4 = **8** Medium | reduce | 1×4 = **4** Low | — |

## Risk details

### R-01 — Applicants cannot get an effective human review of automated declines

About 15% of applications are declined automatically and there is no defined way for an applicant to obtain human intervention, nor do credit analysts have the training or authority to challenge the model.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-05, I-06 · **Gaps:** F-01, F-04
- **Impact driver:** Regulatory and harm to individuals
- **Inherent:** 5×4 = **20** Critical → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-01
- **Controls:**
  - `42001-A.9.2` Define processes for responsible use, incl. human oversight
  - `42001-A.3.2` Define and assign AI roles and responsibilities
  - `42001-A.8.2` Give users the documentation they need to use the AI system properly
  - `27001-6.3` Run security awareness, education and training
  - `27001-5.31` Identify and track legal, regulatory and contractual requirements
  - `LCB-REG-04` Give applicants an explanation and human review of automated credit decisions on request

### R-02 — Rejected applicants receive no meaningful explanation

Rejection letters use a generic reason, so applicants cannot understand or contest the decision and the bank cannot show it meets its explanation duties.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-05 · **Gaps:** F-02
- **Impact driver:** Regulatory
- **Inherent:** 5×3 = **15** High → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-02
- **Controls:**
  - `42001-A.8.5` Inform affected people about the AI system and its decisions
  - `27001-5.34` Protect personal data and meet privacy obligations
  - `27001-5.31` Identify and track legal, regulatory and contractual requirements
  - `LCB-REG-04` Give applicants an explanation and human review of automated credit decisions on request

### R-03 — Model drift or emerging bias goes undetected between validations

The applicant population and economy change; without continuous monitoring, accuracy can degrade or outcomes can become unfair to a group for months before the next validation.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-05 · **Gaps:** F-03
- **Impact driver:** Harm to individuals and credit losses
- **Inherent:** 4×4 = **16** High → **Residual:** 2×4 = **8** Medium
- **Treatment actions:** T-03
- **Controls:**
  - `42001-A.6.2.6` Monitor AI systems in operation (performance, drift, fairness)
  - `42001-A.6.2.4` Verify and validate AI systems before and after release
  - `42001-A.7.4` Define and check data quality requirements for AI
  - `42001-A.5.4` Assess impacts on individuals and groups
  - `42001-A.4.3` Document the data resources used by AI systems
  - `27001-8.16` Monitor systems for anomalous behaviour

### R-04 — Decision logs are too short-lived to reconstruct credit decisions

Logs are deleted after 90 days, so complaints, audits and supervisory questions about older decisions cannot be answered with evidence.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-01 · **Gaps:** F-07
- **Impact driver:** Regulatory
- **Inherent:** 4×3 = **12** High → **Residual:** 1×3 = **3** Low
- **Treatment actions:** T-04
- **Controls:**
  - `42001-A.6.2.8` Define which AI events are logged and for how long
  - `27001-8.15` Produce, protect and retain logs of activities and events
  - `27001-5.33` Protect records against loss, tampering and early deletion

### R-05 — CloudCo contract lacks DORA mandatory clauses

The 2021 contract has no audit and access rights and no exit plan, and misses other DORA clauses such as incident support and termination rights, exposing the bank to supervisory findings and weak leverage in a crisis.

- **AI systems:** AI-01
- **Context issues:** I-02 · **Gaps:** F-09
- **Impact driver:** Regulatory
- **Inherent:** 4×4 = **16** High → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-05
- **Controls:**
  - `27001-5.19` Manage security risks arising from suppliers
  - `27001-5.20` Put agreed security requirements into supplier contracts
  - `27001-5.22` Monitor, review and manage changes in supplier services
  - `27001-5.23` Secure the acquisition, use and exit of cloud services
  - `LCB-REG-02` Maintain and report the DORA register of information for all ICT third-party arrangements

### R-06 — ScoreX is onboarded without adequate AI Act and DORA due diligence

Follows from decision D1. The bank could sign and go live with a vendor high-risk system without checking the provider's conformity, without DORA contract terms and exit options, or could accidentally become the provider by retraining or rebranding it.

- **AI systems:** AI-04
- **Context issues:** I-01, I-02 · **Gaps:** —
- **Impact driver:** Regulatory and harm to individuals
- **Inherent:** 3×5 = **15** High → **Residual:** 2×4 = **8** Medium
- **Treatment actions:** T-06
- **Controls:**
  - `42001-A.10.2` Split AI responsibilities clearly between the bank and its suppliers
  - `42001-A.10.3` Select and manage AI suppliers in line with responsible AI
  - `42001-A.9.4` Use the AI system only for its intended purpose
  - `42001-A.6.2.5` Release AI systems through a documented deployment gate
  - `42001-A.6.2.4` Verify and validate AI systems before and after release
  - `27001-5.19` Manage security risks arising from suppliers
  - `27001-5.20` Put agreed security requirements into supplier contracts
  - `27001-5.22` Monitor, review and manage changes in supplier services
  - `27001-8.32` Control changes to systems through a formal process
  - `LCB-REG-02` Maintain and report the DORA register of information for all ICT third-party arrangements
  - `LCB-REG-05` Check the provider's conformity evidence before go-live (declaration of conformity, CE marking, EU registration, instructions for use)

### R-07 — Production customer data on laptops is leaked or training data is tampered with

Copies of production data on data scientists' laptops could be stolen or lost, and uncontrolled local data makes training-data poisoning hard to detect.

- **AI systems:** AI-01
- **Context issues:** I-03, I-04 · **Gaps:** F-06
- **Impact driver:** Regulatory and reputation
- **Inherent:** 4×4 = **16** High → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-07
- **Controls:**
  - `27001-8.1` Protect information on user endpoint devices
  - `27001-8.3` Restrict access to information to what each role needs
  - `27001-8.11` Mask or pseudonymise data where full values are not needed
  - `27001-8.31` Separate development, test and production environments
  - `27001-5.34` Protect personal data and meet privacy obligations
  - `42001-A.4.3` Document the data resources used by AI systems
  - `42001-A.7.5` Record where AI data comes from and how it was changed

### R-08 — AI incidents are not detected, classified or reported in time

Biased outcomes, model failure or poisoned data are not part of the incident taxonomy, so they may not be escalated, classified under DORA or reported to the AI provider.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-04 · **Gaps:** F-08
- **Impact driver:** Regulatory
- **Inherent:** 3×4 = **12** High → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-08
- **Controls:**
  - `27001-5.24` Plan incident management roles, procedures and playbooks
  - `27001-5.25` Assess events and decide whether they are incidents
  - `27001-5.26` Respond to incidents according to documented procedures
  - `27001-8.15` Produce, protect and retain logs of activities and events
  - `27001-8.16` Monitor systems for anomalous behaviour
  - `42001-A.8.4` Communicate AI incidents to the people who need to know
  - `42001-A.3.3` Provide a channel to report concerns about AI systems
  - `LCB-REG-01` Classify major ICT incidents, incl. AI-caused ones, and report them within DORA deadlines (to the NBB, which forwards them to the ECB)

### R-09 — Credit analysts rubber-stamp model recommendations (automation bias)

Untrained credit analysts tend to follow the score, so human oversight exists on paper only. The AI literacy duty already applies.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-06 · **Gaps:** F-04
- **Impact driver:** Harm to individuals
- **Inherent:** 4×3 = **12** High → **Residual:** 2×2 = **4** Low
- **Treatment actions:** T-09
- **Controls:**
  - `27001-6.3` Run security awareness, education and training
  - `42001-A.4.6` Ensure people working with AI have the needed competences
  - `42001-A.3.2` Define and assign AI roles and responsibilities
  - `42001-A.8.2` Give users the documentation they need to use the AI system properly

### R-10 — No AI governance framework, so compliance cannot be demonstrated

Without an AI policy, an inventory and an impact assessment process, the bank cannot show the supervisor how AI risk is managed, and the fundamental rights impact assessment for ScoreX may not be ready before go-live.

- **AI systems:** AI-01, AI-02, AI-03, AI-04
- **Context issues:** I-01, I-09 · **Gaps:** F-05
- **Impact driver:** Regulatory
- **Inherent:** 4×4 = **16** High → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-10, T-11
- **Controls:**
  - `42001-A.2.2` Document an AI policy approved by top management
  - `42001-A.2.3` Align the AI policy with other policies (security, risk, privacy)
  - `42001-A.3.2` Define and assign AI roles and responsibilities
  - `42001-A.5.2` Define a process to assess the impacts of AI systems
  - `42001-A.5.3` Document and retain impact assessment results
  - `42001-A.5.4` Assess impacts on individuals and groups
  - `42001-A.5.5` Assess wider societal impacts
  - `27001-5.9` Keep an inventory of information and related assets, with owners
  - `27001-5.31` Identify and track legal, regulatory and contractual requirements
  - `LCB-REG-03` Perform a fundamental rights impact assessment before first use and notify the results to the market surveillance authority

### R-11 — Outage at CloudCo or FinModel stops credit decisions

The scoring service depends on one cloud provider today and a SaaS vendor tomorrow; an outage or sudden exit would halt online lending.

- **AI systems:** AI-01, AI-04
- **Context issues:** I-02, I-07 · **Gaps:** —
- **Impact driver:** Operational
- **Inherent:** 3×3 = **9** Medium → **Residual:** 2×3 = **6** Medium
- **Treatment actions:** T-12
- **Controls:**
  - `27001-5.30` Plan, test and maintain ICT readiness for business continuity
  - `27001-8.13` Back up information and software and test restores
  - `27001-5.23` Secure the acquisition, use and exit of cloud services
  - `27001-5.22` Monitor, review and manage changes in supplier services
  - `42001-A.4.5` Document the system and computing resources AI systems depend on
  - `LCB-REG-07` Maintain exit plans for CloudCo and FinModel and a manual fallback for credit decisions

### R-12 — A change to ScoreEngine v1 after 2 Dec 2027 triggers all high-risk obligations

Follows from decision D1. v1 benefits from the AI Act transitional rule only while it is not significantly changed. An unplanned retrain or redesign before retirement would require full provider compliance, incl. conformity assessment.

- **AI systems:** AI-01
- **Context issues:** I-01 · **Gaps:** —
- **Impact driver:** Regulatory
- **Inherent:** 2×4 = **8** Medium → **Residual:** 1×4 = **4** Low
- **Treatment actions:** T-13
- **Controls:**
  - `27001-8.32` Control changes to systems through a formal process
  - `LCB-REG-06` Change gate for ScoreEngine v1 - assess every change after 2 Dec 2027 for significance under the AI Act transitional rule
````

---

### File: `docs/03-risk/03-ai-impact-assessment.md`

````markdown
# 3.3 AI system impact assessment and fundamental rights impact assessment: ScoreX

**Covers:** ISO/IEC 42001 clause 6.1.4 and controls A.5.2 to A.5.5 (AI system impact assessment), **combined** with the EU AI Act fundamental rights impact assessment (FRIA, Art. 27) that a deployer of a credit-scoring system must perform before first use. It complements, and does not replace, the GDPR data protection impact assessment (Art. 35 GDPR; AI Act Art. 27(4)).

| Field | Value |
|---|---|
| System | AI-04 ScoreX, provided by FinModel Ltd (fictional) |
| Bank's role | Deployer (decision D1) |
| Status | **Draft v0.3**, to be finalised before go-live (treatment T-11, due 15 Dec 2027) |
| Owner | Chief Risk Officer, with the DPO and the Head of Retail Lending |
| Next steps | Finalise after acceptance testing; notify the results to the market surveillance authority (Art. 27(3)); update whenever any element below changes (Art. 27(2)) |

## (a) How the bank will use the system

Consumer loan and credit card applications submitted in the app, on the website or in branches are sent to the ScoreX API. ScoreX returns a score and up to four reason codes. The loan origination system applies three bands: approve (high scores, loans up to €15k), refer to a credit analyst (middle band), decline (low scores). After treatment T-01, any applicant whose application is declined automatically can ask for a human review, and credit analysts can overturn the recommendation.

## (b) Period and frequency of use

Continuous, from go-live in Q1 2028 for at least five years (contract term). Expected volume about 25,000 applications per month, peaking in spring and before the holidays.

## (c) People and groups likely to be affected

| Group | Why they need specific attention |
|---|---|
| All consumer credit applicants in Belgium | Direct effect on access to credit and its price |
| Young adults and recent arrivals with a thin credit history | Little data, so models tend to score them as riskier |
| Self-employed and platform workers | Irregular income patterns can be misread as instability |
| Older applicants | Risk of age acting as a proxy in features such as account tenure |
| Women | Historical lending data can carry past bias (e.g. career breaks) |
| People with disabilities | The online journey and any document checks must be accessible; human review must be reachable |

## (d) Specific risks of harm

Scale as in the [methodology](01-risk-methodology.md): likelihood (L) and harm to individuals (H), before mitigation.

| Right or interest (EU Charter of Fundamental Rights) | How ScoreX could harm it | L | H | Linked risk |
|---|---|---|---|---|
| Non-discrimination (Art. 21) | Proxy variables reproduce historical bias against a protected group | 3 | 4 | R-03 |
| Protection of personal data (Art. 8) | Excessive data sent to the vendor; leak at the vendor or in the bank | 2 | 4 | R-06, R-07 |
| Consumer protection (Art. 38) | Wrongful approvals lead to over-indebtedness; wrongful declines exclude creditworthy people | 3 | 3 | R-03 |
| Right to an effective remedy (Art. 47) | Applicants cannot understand or contest an automated decline | 4 | 3 | R-01, R-02 |
| Human dignity and autonomy (Art. 1) | Decisions taken without any meaningful human involvement | 3 | 3 | R-01, R-09 |

**Societal impact (ISO/IEC 42001 A.5.5).** Systematic declines for the groups above would reduce financial inclusion and push people toward high-cost credit outside the regulated market. The model's compute footprint is small (scoring only, training at the vendor) and is not a material environmental issue.

## (e) Human oversight measures

- Credit analysts review every referral and, on request, every automated decline (T-01).
- Credit analysts receive the provider's instructions for use, the reason codes and training on automation bias before go-live (T-09, control `42001-A.8.2`).
- Override rates are monitored monthly: a very low override rate is treated as a warning sign of rubber-stamping, not as success (T-03).
- Credit analysts have written authority to overturn a recommendation and are not measured on agreement with the model (control `42001-A.3.2`).

## (f) What happens if a risk materialises

| Trigger | Response |
|---|---|
| Fairness metric breaches its threshold for a group | Escalate to MRM; refer that segment to manual review; inform FinModel (T-03) |
| The system presents a risk to health, safety or fundamental rights | Suspend use, inform the provider and the market surveillance authority (AI Act Art. 26(5)); fall back to manual underwriting (T-12) |
| Serious incident (e.g. a systematic discriminatory outcome) | Inform the provider first, then the authorities, through the AI-extended incident process (T-08) |
| Complaint from an applicant | Human review, explanation of the main reasons, escalation route to the bank's complaints office and to Ombudsfin |

Internal governance: the AI policy (T-10) assigns ownership; the Chief Risk Officer reports the assessment's status to the Executive Committee every quarter until go-live.

## Conclusion of the draft

The deployment can be acceptable **only if** four conditions are met before go-live:

1. Human review on request and real override authority are in place (T-01, T-09).
2. Applicants receive the main reasons for a decision (T-02).
3. Fairness and drift monitoring with thresholds is running, including on the groups in section (c) (T-03).
4. FinModel's conformity evidence and acceptance testing on the bank's own population show no unacceptable disparity (T-06).

## 🎓 Key takeaways

- One assessment can satisfy both ISO/IEC 42001 (6.1.4) and the AI Act FRIA (Art. 27) if it follows the six FRIA elements (a) to (f).
- The FRIA looks at harm to **people**; the risk register looks at risk to the **bank**. Each feeds the other.
- A FRIA ends with conditions, not with "approved". Those conditions become treatment actions.
````

---

### File: `docs/04-controls/01-statement-of-applicability.md`

````markdown
# 4.1 Statement of Applicability (slice)

<!-- GENERATED by scripts/grc.py from data/*.yaml. Edit the YAML, not this file. -->

**Covers:** ISO/IEC 27001 and ISO/IEC 42001 clause 6.1.3 d). A full SoA lists **every** Annex A control (93 in ISO/IEC 27001:2022, 38 in ISO/IEC 42001:2023) with a justification for inclusion or exclusion. This slice lists the controls selected to treat the risks in the [risk register](../03-risk/02-risk-register.md), plus two exclusions as examples of how to justify one. Physical controls (ISO/IEC 27001 7.1 to 7.14) are not repeated here: the data centres that host the in-scope applications are covered by the bank's existing certificate for data-centre operations (see the scope). Descriptions are written in our own words; the ISO text is not reproduced.

## Summary

| Source | Implemented | Partially implemented | Planned | Not applicable | Total |
|---|---|---|---|---|---|
| ISO/IEC 27001 | 2 | 18 | 1 | 1 | 22 |
| ISO/IEC 42001 | 0 | 8 | 16 | 1 | 25 |
| Lowland Credit Bank | 0 | 2 | 5 | 0 | 7 |

## ISO/IEC 27001:2022 Annex A

| Control | What it requires (own words) | Applicable | Justification | Status | Treats | Evidence |
|---|---|---|---|---|---|---|
| `27001-5.9` | Keep an inventory of information and related assets, with owners | Yes | Needed to know which data, models and systems support credit decisions | Partially implemented | R-10 | DORA ICT asset register exists; models and training datasets are missing |
| `27001-5.19` | Manage security risks arising from suppliers | Yes | CloudCo hosts the ML platform; FinModel will provide the scoring model | Partially implemented | R-05, R-06 | Third-party risk policy (2024, DORA-aligned) |
| `27001-5.20` | Put agreed security requirements into supplier contracts | Yes | DORA prescribes mandatory contract clauses for ICT services | Partially implemented | R-05, R-06 | CloudCo contract (2021) has no audit rights and no exit plan (F-09) |
| `27001-5.22` | Monitor, review and manage changes in supplier services | Yes | Vendor model and cloud service change over time and must be monitored | Partially implemented | R-05, R-06, R-11 | Annual supplier review for CloudCo only |
| `27001-5.23` | Secure the acquisition, use and exit of cloud services | Yes | ML platform and data pipelines run at CloudCo | Partially implemented | R-05, R-11 | Cloud security baseline; no tested exit plan |
| `27001-5.24` | Plan incident management roles, procedures and playbooks | Yes | Incidents on the credit service must be handled and reported | Partially implemented | R-08 | DORA incident procedure (2024); no AI playbooks (F-08) |
| `27001-5.25` | Assess events and decide whether they are incidents | Yes | Classification decides if an event is a DORA major incident or an AI Act serious incident | Partially implemented | R-08 | DORA classification matrix; AI events not in the taxonomy |
| `27001-5.26` | Respond to incidents according to documented procedures | Yes | Containment and recovery of the credit service | Implemented | R-08 | Incident tickets and post-incident reports |
| `27001-5.30` | Plan, test and maintain ICT readiness for business continuity | Yes | Credit decisioning is a critical function for the bank | Partially implemented | R-11 | BCP covers core banking; no manual fallback for credit decisions |
| `27001-5.31` | Identify and track legal, regulatory and contractual requirements | Yes | DORA, AI Act, GDPR and consumer credit law all apply to the scope | Partially implemented | R-01, R-02, R-10 | Compliance obligations register exists; AI Act and CCD2 not yet added |
| `27001-5.33` | Protect records against loss, tampering and early deletion | Yes | Decision records support complaints, audits and supervisory requests | Partially implemented | R-04 | Retention schedule; decision logs kept only 90 days (F-07) |
| `27001-5.34` | Protect personal data and meet privacy obligations | Yes | Scoring processes personal and financial data of applicants | Partially implemented | R-02, R-07 | DPIA for ScoreEngine (2023), not updated for ScoreX |
| `27001-6.3` | Run security awareness, education and training | Yes | Staff operating and overseeing the system need relevant skills | Partially implemented | R-01, R-09 | Annual security e-learning; no AI content (F-04) |
| `27001-8.1` | Protect information on user endpoint devices | Yes | Data scientists hold production data on laptops (F-06) | Partially implemented | R-07 | Disk encryption and EDR; no restriction on local data copies |
| `27001-8.3` | Restrict access to information to what each role needs | Yes | Training data contains personal and financial data | Partially implemented | R-07 | Role-based access in core banking; broad access in the analytics zone |
| `27001-8.11` | Mask or pseudonymise data where full values are not needed | Yes | Model training rarely needs direct identifiers | Planned | R-07 | None yet |
| `27001-8.13` | Back up information and software and test restores | Yes | Models, features and decision logs must be recoverable | Implemented | R-11 | Backup policy; quarterly restore tests |
| `27001-8.15` | Produce, protect and retain logs of activities and events | Yes | Logs are needed to detect incidents and to reconstruct credit decisions | Partially implemented | R-04, R-08 | Central log platform; ScoreEngine decision logs kept 90 days (F-07) |
| `27001-8.16` | Monitor systems for anomalous behaviour | Yes | Unusual approval or decline patterns can signal attacks or model failure | Partially implemented | R-03, R-08 | SOC monitoring of infrastructure; no business-level model monitoring |
| `27001-8.30` | Direct and monitor outsourced system development | No | No software development is outsourced within the scope. ScoreX is bought as a finished service and governed through supplier controls 5.19 to 5.23. | Not applicable | — | — |
| `27001-8.31` | Separate development, test and production environments | Yes | Model development currently touches production data (F-06) | Partially implemented | R-07 | Separate environments for applications, not for analytics |
| `27001-8.32` | Control changes to systems through a formal process | Yes | Model changes can alter decisions and the bank's AI Act position | Partially implemented | R-06, R-12 | IT change process; model retraining not treated as a change |

## ISO/IEC 42001:2023 Annex A

| Control | What it requires (own words) | Applicable | Justification | Status | Treats | Evidence |
|---|---|---|---|---|---|---|
| `42001-A.2.2` | Document an AI policy approved by top management | Yes | Foundation for all AI governance; none exists (F-05) | Planned | R-10 | None yet |
| `42001-A.2.3` | Align the AI policy with other policies (security, risk, privacy) | Yes | The AI policy must plug into the existing DORA ICT risk framework rather than duplicate it | Planned | R-10 | None yet |
| `42001-A.3.2` | Define and assign AI roles and responsibilities | Yes | Ownership of the model, oversight and validation must be explicit | Partially implemented | R-01, R-09, R-10 | Model owner named; oversight role of credit analysts undefined |
| `42001-A.3.3` | Provide a channel to report concerns about AI systems | Yes | Staff and customers may spot unfair or wrong outcomes first | Planned | R-08 | Whistleblowing channel exists but does not mention AI |
| `42001-A.4.3` | Document the data resources used by AI systems | Yes | Data sources drive model behaviour and bias | Partially implemented | R-03, R-07 | Feature list in model documentation; no data lineage |
| `42001-A.4.5` | Document the system and computing resources AI systems depend on | Yes | The scoring service depends on CloudCo and, later, FinModel | Partially implemented | R-11 | Architecture diagram (2023) |
| `42001-A.4.6` | Ensure people working with AI have the needed competences | Yes | Credit analysts, data scientists and managers need different AI skills | Planned | R-09 | None yet (F-04) |
| `42001-A.5.2` | Define a process to assess the impacts of AI systems | Yes | Required before deploying a system that decides on access to credit | Planned | R-10 | None yet (F-05) |
| `42001-A.5.3` | Document and retain impact assessment results | Yes | Results must be shown to the supervisor and kept up to date | Planned | R-10 | Draft in docs/03-risk/03-ai-impact-assessment.md |
| `42001-A.5.4` | Assess impacts on individuals and groups | Yes | Applicants can be harmed by wrong or discriminatory decisions | Planned | R-03, R-10 | Draft impact assessment |
| `42001-A.5.5` | Assess wider societal impacts | Yes | Systematic exclusion from credit affects financial inclusion | Planned | R-10 | Draft impact assessment |
| `42001-A.6.2.4` | Verify and validate AI systems before and after release | Yes | MRM validates v1; ScoreX needs acceptance testing on the bank's population | Partially implemented | R-03, R-06 | MRM validation report 2025 |
| `42001-A.6.2.5` | Release AI systems through a documented deployment gate | Yes | ScoreX go-live must not happen before legal and risk checks are complete | Planned | R-06 | None yet |
| `42001-A.6.2.6` | Monitor AI systems in operation (performance, drift, fairness) | Yes | Model behaviour degrades as the applicant population changes | Partially implemented | R-03 | Ad hoc monitoring notebooks (F-03) |
| `42001-A.6.2.8` | Define which AI events are logged and for how long | Yes | Each decision must be reconstructable (inputs, score, version, override) | Partially implemented | R-04 | Logs exist; 90-day retention (F-07) |
| `42001-A.7.4` | Define and check data quality requirements for AI | Yes | Input data must be relevant and representative of applicants | Partially implemented | R-03 | Data quality checks in pipelines; no representativeness checks |
| `42001-A.7.5` | Record where AI data comes from and how it was changed | Yes | Provenance is needed to detect tampering or poisoning of training data | Planned | R-07 | None yet |
| `42001-A.8.2` | Give users the documentation they need to use the AI system properly | Yes | Credit analysts must understand scores, reason codes and limits | Planned | R-01, R-09 | None yet |
| `42001-A.8.4` | Communicate AI incidents to the people who need to know | Yes | Provider, supervisor and affected applicants may need to be informed | Planned | R-08 | None yet |
| `42001-A.8.5` | Inform affected people about the AI system and its decisions | Yes | Applicants have rights to information and explanation | Partially implemented | R-02 | Privacy notice mentions automated decisions; letters are generic (F-02) |
| `42001-A.9.2` | Define processes for responsible use, incl. human oversight | Yes | 15% of applications are declined with no human involved (F-01) | Planned | R-01 | None yet |
| `42001-A.9.4` | Use the AI system only for its intended purpose | Yes | Using ScoreX outside the provider's intended purpose would make the bank a provider | Planned | R-06 | None yet |
| `42001-A.10.2` | Split AI responsibilities clearly between the bank and its suppliers | Yes | Provider and deployer duties differ and must be written down | Planned | R-06 | None yet |
| `42001-A.10.3` | Select and manage AI suppliers in line with responsible AI | Yes | ScoreX is a high-risk system supplied by a third party | Planned | R-06 | None yet |
| `42001-A.10.4` | Consider the needs of customers of the bank's AI products | No | The bank does not supply AI systems or AI services to customers in this scope. Loan applicants are people affected by the system (AI subjects), covered by A.5.4 and A.8.5. | Not applicable | — | — |

## Bank-specific regulatory controls

ISO allows an organisation to add its own controls. These cover regulatory duties that no single Annex A control addresses.

| Control | What it requires (own words) | Applicable | Justification | Status | Treats | Evidence |
|---|---|---|---|---|---|---|
| `LCB-REG-01` | Classify major ICT incidents, incl. AI-caused ones, and report them within DORA deadlines (to the NBB, which forwards them to the ECB) | Yes | ISO incident controls do not prescribe regulatory timelines or templates | Partially implemented | R-08 | DORA reporting procedure; AI scenarios missing |
| `LCB-REG-02` | Maintain and report the DORA register of information for all ICT third-party arrangements | Yes | Regulatory reporting format not covered by ISO supplier controls | Partially implemented | R-05, R-06 | Register submitted 2025 and 2026; FinModel to be added |
| `LCB-REG-03` | Perform a fundamental rights impact assessment before first use and notify the results to the market surveillance authority | Yes | Explicit AI Act duty for deployers of credit-scoring systems | Planned | R-10 | Draft FRIA |
| `LCB-REG-04` | Give applicants an explanation and human review of automated credit decisions on request | Yes | Required now by consumer credit law and GDPR, and by the AI Act from Dec 2027 | Planned | R-01, R-02 | None yet |
| `LCB-REG-05` | Check the provider's conformity evidence before go-live (declaration of conformity, CE marking, EU registration, instructions for use) | Yes | Good practice for a deployer; supports use in line with instructions | Planned | R-06 | None yet |
| `LCB-REG-06` | Change gate for ScoreEngine v1 - assess every change after 2 Dec 2027 for significance under the AI Act transitional rule | Yes | A significant change would trigger all high-risk requirements for a system due for retirement | Planned | R-12 | None yet |
| `LCB-REG-07` | Maintain exit plans for CloudCo and FinModel and a manual fallback for credit decisions | Yes | DORA requires exit strategies for ICT services supporting critical functions | Planned | R-11 | None yet |
````

---

### File: `docs/04-controls/02-crosswalk.md`

````markdown
# 4.2 Crosswalk: controls ↔ DORA ↔ EU AI Act

<!-- GENERATED by scripts/grc.py from data/*.yaml. Edit the YAML, not this file. -->

One control, several obligations: this is where an integrated management system saves effort. Each applicable control from the [SoA](01-statement-of-applicability.md) is mapped to the DORA and AI Act articles it helps to meet. A mapping means the control **contributes evidence** for the article; it does not mean the article is fully met by that control alone.

## By control

| Control | What it requires (own words) | DORA | EU AI Act | Other | Treats |
|---|---|---|---|---|---|
| `27001-5.9` | Keep an inventory of information and related assets, with owners | Art. 8 | — | — | R-10 |
| `27001-5.19` | Manage security risks arising from suppliers | Art. 28 | — | — | R-05, R-06 |
| `27001-5.20` | Put agreed security requirements into supplier contracts | Art. 30 | — | RTS (EU) 2024/1773 | R-05, R-06 |
| `27001-5.22` | Monitor, review and manage changes in supplier services | Art. 28 | Art. 26(5) | — | R-05, R-06, R-11 |
| `27001-5.23` | Secure the acquisition, use and exit of cloud services | Art. 28, Art. 30 | — | — | R-05, R-11 |
| `27001-5.24` | Plan incident management roles, procedures and playbooks | Art. 17 | Art. 26(5) | — | R-08 |
| `27001-5.25` | Assess events and decide whether they are incidents | Art. 18 | Art. 3(49) | RTS (EU) 2024/1772 | R-08 |
| `27001-5.26` | Respond to incidents according to documented procedures | Art. 17, Art. 19 | Art. 26(5) | — | R-08 |
| `27001-5.30` | Plan, test and maintain ICT readiness for business continuity | Art. 11, Art. 12 | — | — | R-11 |
| `27001-5.31` | Identify and track legal, regulatory and contractual requirements | Art. 6 | Art. 26, Art. 27 | GDPR, CCD2 | R-01, R-02, R-10 |
| `27001-5.33` | Protect records against loss, tampering and early deletion | — | Art. 26(6) | GDPR Art. 5(1)(e) | R-04 |
| `27001-5.34` | Protect personal data and meet privacy obligations | — | Art. 26(9) | GDPR Art. 22, GDPR Art. 35 | R-02, R-07 |
| `27001-6.3` | Run security awareness, education and training | Art. 13(6) | Art. 4 | — | R-01, R-09 |
| `27001-8.1` | Protect information on user endpoint devices | Art. 9 | — | — | R-07 |
| `27001-8.3` | Restrict access to information to what each role needs | Art. 9(4)(c) | — | — | R-07 |
| `27001-8.11` | Mask or pseudonymise data where full values are not needed | Art. 9 | — | GDPR Art. 32 | R-07 |
| `27001-8.13` | Back up information and software and test restores | Art. 12 | — | — | R-11 |
| `27001-8.15` | Produce, protect and retain logs of activities and events | Art. 10 | Art. 12, Art. 26(6) | RTS (EU) 2024/1774 | R-04, R-08 |
| `27001-8.16` | Monitor systems for anomalous behaviour | Art. 10 | Art. 26(5) | — | R-03, R-08 |
| `27001-8.31` | Separate development, test and production environments | Art. 9 | — | RTS (EU) 2024/1774 | R-07 |
| `27001-8.32` | Control changes to systems through a formal process | Art. 9(4)(e), Art. 8(3) | Art. 25(1), Art. 111(2) | — | R-06, R-12 |
| `42001-A.2.2` | Document an AI policy approved by top management | Art. 5 | Art. 26(1) | — | R-10 |
| `42001-A.2.3` | Align the AI policy with other policies (security, risk, privacy) | Art. 6 | — | — | R-10 |
| `42001-A.3.2` | Define and assign AI roles and responsibilities | Art. 5 | Art. 26(2) | — | R-01, R-09, R-10 |
| `42001-A.3.3` | Provide a channel to report concerns about AI systems | — | Art. 87 | — | R-08 |
| `42001-A.4.3` | Document the data resources used by AI systems | Art. 8 | Art. 26(4) | — | R-03, R-07 |
| `42001-A.4.5` | Document the system and computing resources AI systems depend on | Art. 8, Art. 28 | — | — | R-11 |
| `42001-A.4.6` | Ensure people working with AI have the needed competences | Art. 13(6) | Art. 4, Art. 26(2) | — | R-09 |
| `42001-A.5.2` | Define a process to assess the impacts of AI systems | — | Art. 27 | GDPR Art. 35 | R-10 |
| `42001-A.5.3` | Document and retain impact assessment results | — | Art. 27(3) | — | R-10 |
| `42001-A.5.4` | Assess impacts on individuals and groups | — | Art. 27(1) | CCD2 | R-03, R-10 |
| `42001-A.5.5` | Assess wider societal impacts | — | Art. 27(1) | — | R-10 |
| `42001-A.6.2.4` | Verify and validate AI systems before and after release | — | Art. 15, Art. 26(1) | EBA/GL/2020/06 | R-03, R-06 |
| `42001-A.6.2.5` | Release AI systems through a documented deployment gate | Art. 8(3) | Art. 26(1), Art. 27 | — | R-06 |
| `42001-A.6.2.6` | Monitor AI systems in operation (performance, drift, fairness) | Art. 10 | Art. 26(5) | — | R-03 |
| `42001-A.6.2.8` | Define which AI events are logged and for how long | Art. 10 | Art. 12, Art. 26(6) | — | R-04 |
| `42001-A.7.4` | Define and check data quality requirements for AI | — | Art. 26(4), Art. 10 | — | R-03 |
| `42001-A.7.5` | Record where AI data comes from and how it was changed | Art. 9 | Art. 10 | — | R-07 |
| `42001-A.8.2` | Give users the documentation they need to use the AI system properly | — | Art. 13, Art. 14 | — | R-01, R-09 |
| `42001-A.8.4` | Communicate AI incidents to the people who need to know | Art. 14, Art. 19 | Art. 26(5), Art. 73 | — | R-08 |
| `42001-A.8.5` | Inform affected people about the AI system and its decisions | — | Art. 26(11), Art. 86 | CCD2 Art. 18, GDPR Arts. 13-15, GDPR Art. 22 | R-02 |
| `42001-A.9.2` | Define processes for responsible use, incl. human oversight | — | Art. 14, Art. 26(1), Art. 26(2) | GDPR Art. 22(3) | R-01 |
| `42001-A.9.4` | Use the AI system only for its intended purpose | — | Art. 25(1), Art. 26(1) | — | R-06 |
| `42001-A.10.2` | Split AI responsibilities clearly between the bank and its suppliers | Art. 30 | Art. 25 | — | R-06 |
| `42001-A.10.3` | Select and manage AI suppliers in line with responsible AI | Art. 28, Art. 29, Art. 30 | Art. 26(1), Art. 47, Art. 48, Art. 49 | — | R-06 |
| `LCB-REG-01` | Classify major ICT incidents, incl. AI-caused ones, and report them within DORA deadlines (to the NBB, which forwards them to the ECB) | Art. 18, Art. 19 | — | RTS (EU) 2024/1772, ITS (EU) 2025/302 | R-08 |
| `LCB-REG-02` | Maintain and report the DORA register of information for all ICT third-party arrangements | Art. 28(3) | — | ITS (EU) 2024/2956 | R-05, R-06 |
| `LCB-REG-03` | Perform a fundamental rights impact assessment before first use and notify the results to the market surveillance authority | — | Art. 27 | GDPR Art. 35 | R-10 |
| `LCB-REG-04` | Give applicants an explanation and human review of automated credit decisions on request | — | Art. 26(11), Art. 86 | CCD2 Art. 18, GDPR Art. 22(3) | R-01, R-02 |
| `LCB-REG-05` | Check the provider's conformity evidence before go-live (declaration of conformity, CE marking, EU registration, instructions for use) | — | Art. 13, Art. 26(1), Art. 47, Art. 48, Art. 49 | — | R-06 |
| `LCB-REG-06` | Change gate for ScoreEngine v1 - assess every change after 2 Dec 2027 for significance under the AI Act transitional rule | — | Art. 25(1), Art. 111(2) | — | R-12 |
| `LCB-REG-07` | Maintain exit plans for CloudCo and FinModel and a manual fallback for credit decisions | Art. 11, Art. 28(8) | — | — | R-11 |

## DORA coverage

*DORA - Regulation (EU) 2022/2554*

| Article | Topic | Controls |
|---|---|---|
| Art. 5 | Governance and organisation (management body responsibility) | `42001-A.2.2`, `42001-A.3.2` |
| Art. 6 | ICT risk management framework | `27001-5.31`, `42001-A.2.3` |
| Art. 8 | Identification of functions, assets and dependencies | `27001-5.9`, `42001-A.4.3`, `42001-A.4.5`, `27001-8.32` (8(3)), `42001-A.6.2.5` (8(3)) |
| Art. 9 | Protection and prevention | `27001-8.1`, `27001-8.11`, `27001-8.31`, `42001-A.7.5`, `27001-8.3` (9(4)(c)), `27001-8.32` (9(4)(e)) |
| Art. 10 | Detection of anomalous activities | `27001-8.15`, `27001-8.16`, `42001-A.6.2.6`, `42001-A.6.2.8` |
| Art. 11 | Response and recovery, ICT business continuity | `27001-5.30`, `LCB-REG-07` |
| Art. 12 | Backup, restoration and recovery | `27001-5.30`, `27001-8.13` |
| Art. 13 | Learning and evolving, training | `27001-6.3` (13(6)), `42001-A.4.6` (13(6)) |
| Art. 14 | Communication | `42001-A.8.4` |
| Art. 17 | ICT-related incident management process | `27001-5.24`, `27001-5.26` |
| Art. 18 | Classification of incidents and cyber threats | `27001-5.25`, `LCB-REG-01` |
| Art. 19 | Reporting of major ICT-related incidents | `27001-5.26`, `42001-A.8.4`, `LCB-REG-01` |
| Art. 24 | General requirements for resilience testing | *Not covered by this slice* |
| Art. 25 | Testing of ICT tools and systems | *Not covered by this slice* |
| Art. 26 | Threat-led penetration testing (TLPT) | *Not covered by this slice* |
| Art. 28 | ICT third-party risk - general principles, register, exit | `27001-5.19`, `27001-5.22`, `27001-5.23`, `42001-A.10.3`, `42001-A.4.5`, `LCB-REG-02` (28(3)), `LCB-REG-07` (28(8)) |
| Art. 29 | ICT concentration risk assessment | `42001-A.10.3` |
| Art. 30 | Key contractual provisions | `27001-5.20`, `27001-5.23`, `42001-A.10.2`, `42001-A.10.3` |

## EU AI Act coverage

*EU AI Act - Regulation (EU) 2024/1689, as amended by the Digital Omnibus on AI*

| Article | Topic | Controls |
|---|---|---|
| Art. 3 | Definitions (incl. serious incident) | `27001-5.25` (3(49)) |
| Art. 4 | AI literacy | `27001-6.3`, `42001-A.4.6` |
| Art. 9 | Risk management system (provider) | *Not covered by this slice* |
| Art. 10 | Data and data governance (provider) | `42001-A.7.4`, `42001-A.7.5` |
| Art. 12 | Record-keeping, automatic logs (provider) | `27001-8.15`, `42001-A.6.2.8` |
| Art. 13 | Transparency and instructions for use for deployers | `42001-A.8.2`, `LCB-REG-05` |
| Art. 14 | Human oversight | `42001-A.8.2`, `42001-A.9.2` |
| Art. 15 | Accuracy, robustness and cybersecurity | `42001-A.6.2.4` |
| Art. 25 | Responsibilities along the AI value chain | `42001-A.10.2`, `27001-8.32` (25(1)), `42001-A.9.4` (25(1)), `LCB-REG-06` (25(1)) |
| Art. 26 | Obligations of deployers of high-risk AI systems | `27001-5.31`, `42001-A.10.3` (26(1)), `42001-A.2.2` (26(1)), `42001-A.6.2.4` (26(1)), `42001-A.6.2.5` (26(1)), `42001-A.9.2` (26(1)), `42001-A.9.4` (26(1)), `LCB-REG-05` (26(1)), `42001-A.3.2` (26(2)), `42001-A.4.6` (26(2)), `42001-A.9.2` (26(2)), `42001-A.4.3` (26(4)), `42001-A.7.4` (26(4)), `27001-5.22` (26(5)), `27001-5.24` (26(5)), `27001-5.26` (26(5)), `27001-8.16` (26(5)), `42001-A.6.2.6` (26(5)), `42001-A.8.4` (26(5)), `27001-5.33` (26(6)), `27001-8.15` (26(6)), `42001-A.6.2.8` (26(6)), `27001-5.34` (26(9)), `42001-A.8.5` (26(11)), `LCB-REG-04` (26(11)) |
| Art. 27 | Fundamental rights impact assessment | `27001-5.31`, `42001-A.5.2`, `42001-A.6.2.5`, `LCB-REG-03`, `42001-A.5.4` (27(1)), `42001-A.5.5` (27(1)), `42001-A.5.3` (27(3)) |
| Art. 47 | EU declaration of conformity | `42001-A.10.3`, `LCB-REG-05` |
| Art. 48 | CE marking | `42001-A.10.3`, `LCB-REG-05` |
| Art. 49 | Registration in the EU database | `42001-A.10.3`, `LCB-REG-05` |
| Art. 50 | Transparency for certain AI systems (chatbots, generated content) | *Not covered by this slice* |
| Art. 72 | Post-market monitoring (provider) | *Not covered by this slice* |
| Art. 73 | Reporting of serious incidents (provider) | `42001-A.8.4` |
| Art. 86 | Right to explanation of individual decision-making | `42001-A.8.5`, `LCB-REG-04` |
| Art. 87 | Reporting of infringements | `42001-A.3.3` |
| Art. 111 | AI systems already on the market or in service | `27001-8.32` (111(2)), `LCB-REG-06` (111(2)) |

## What the mapping shows

- **20 of 52 applicable controls serve DORA and the AI Act at the same time**: `27001-5.22`, `27001-5.24`, `27001-5.25`, `27001-5.26`, `27001-5.31`, `27001-6.3`, `27001-8.15`, `27001-8.16`, `27001-8.32`, `42001-A.2.2`, `42001-A.3.2`, `42001-A.4.3`, `42001-A.4.6`, `42001-A.6.2.5`, `42001-A.6.2.6`, `42001-A.6.2.8`, `42001-A.7.5`, `42001-A.8.4`, `42001-A.10.2`, `42001-A.10.3`.
- **7 bank-specific controls** were needed because ISO controls describe *how to manage* a topic but not the *regulatory deliverable* (major incident report to the supervisor, register of information, FRIA notification, explanation to applicants).
- Articles marked *Not covered by this slice* are outside the credit-decisioning slice (e.g. DORA resilience testing, AI Act chatbot transparency for Ask Lowland) and stay on the bank-wide roadmap.
````

---

### File: `docs/04-controls/03-risk-treatment-plan.md`

````markdown
# 4.3 Risk treatment plan

<!-- GENERATED by scripts/grc.py from data/*.yaml. Edit the YAML, not this file. -->

**Covers:** ISO/IEC 27001 and ISO/IEC 42001 clauses 6.1.3 and 6.2. Priorities: **P1** a legal duty already applies or the risk is critical; **P2** needed before the ScoreX go-live; **P3** improvement.

| Priority | Actions |
|---|---|
| P1 | 5 |
| P2 | 6 |
| P3 | 2 |

## Actions

| ID | Action | Risks | Controls | Owner | Due | Priority | Status |
|---|---|---|---|---|---|---|---|
| T-01 | Define a "human review on request" process for automated declines, with a response time, and give credit analysts authority to overturn the model | R-01 | `42001-A.9.2`, `42001-A.3.2`, `LCB-REG-04` | Head of Retail Lending | 2027-02-28 | P1 | Not started |
| T-02 | Replace generic rejection letters with the main reasons for the decision, generated from the model's reason codes, and an explanation on request | R-02 | `42001-A.8.5`, `27001-5.34`, `LCB-REG-04` | Head of Retail Lending | 2027-02-28 | P1 | Not started |
| T-04 | Extend decision log retention to at least six months, aligned with the bank's record retention schedule, and make logs tamper-evident | R-04 | `27001-8.15`, `42001-A.6.2.8`, `27001-5.33` | Head of IT Operations | 2027-03-31 | P2 | Not started |
| T-07 | Move model development to a secure analytics workspace with pseudonymised data, block local copies and delete existing ones | R-07 | `27001-8.31`, `27001-8.11`, `27001-8.1`, `27001-8.3`, `42001-A.7.5` | Chief Information Security Officer | 2027-03-31 | P1 | Not started |
| T-09 | Launch an AI literacy programme for the management body, credit analysts (incl. automation bias and overrides) and IT and risk staff, and track completion | R-09 | `27001-6.3`, `42001-A.4.6` | Head of HR | 2027-03-31 | P1 | Not started |
| T-10 | Adopt an AI policy approved by the Board, an AI inventory linked to the DORA ICT asset register, and an impact assessment procedure | R-10 | `42001-A.2.2`, `42001-A.2.3`, `27001-5.9`, `42001-A.5.2` | Chief Risk Officer | 2027-03-31 | P1 | Not started |
| T-03 | Set up monthly drift and fairness monitoring with thresholds that escalate to Model Risk Management | R-03 | `42001-A.6.2.6`, `42001-A.7.4`, `27001-8.16` | Head of Data & AI | 2027-06-30 | P2 | Not started |
| T-05 | Renegotiate the CloudCo contract to add audit and access rights, an exit plan and the other DORA mandatory clauses, and update the register of information | R-05 | `27001-5.20`, `27001-5.23`, `LCB-REG-02` | Chief Information Officer | 2027-06-30 | P2 | Not started |
| T-08 | Add AI incidents to the incident taxonomy and playbooks, map them to DORA classification and to AI Act serious incidents, and run a tabletop exercise | R-08 | `27001-5.24`, `27001-5.25`, `42001-A.8.4`, `LCB-REG-01` | Chief Information Security Officer | 2027-06-30 | P2 | Not started |
| T-06 | Run ScoreX due diligence before signing - DORA pre-contract and concentration assessment, DORA contract clauses incl. exit, provider conformity evidence, acceptance testing on the bank's population, and a ban on rebranding or unapproved retraining | R-06 | `42001-A.10.3`, `42001-A.10.2`, `42001-A.6.2.4`, `27001-5.20`, `LCB-REG-05` | Head of Retail Lending | 2027-09-30 | P2 | Not started |
| T-12 | Write and test a manual fallback procedure for credit decisions and exit plans for CloudCo and FinModel | R-11 | `LCB-REG-07`, `27001-5.30` | Chief Information Officer | 2027-09-30 | P3 | Not started |
| T-13 | Introduce a change gate for ScoreEngine v1 from 1 Nov 2027 - only emergency fixes, each assessed by MRM and Legal against the AI Act transitional rule | R-12 | `LCB-REG-06`, `27001-8.32` | Head of Data & AI | 2027-11-01 | P3 | Not started |
| T-11 | Finalise the fundamental rights impact assessment for ScoreX, update the DPIA and notify the market surveillance authority before first use | R-10 | `LCB-REG-03`, `42001-A.5.3`, `42001-A.5.4` | Chief Risk Officer | 2027-12-15 | P2 | In progress |

## Timeline

```mermaid
gantt
    title Treatment plan
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section P1
    T-01 Human review on request :t01, 2027-01-04, 2027-02-28
    T-02 Reasons in rejection letters :t02, 2027-01-04, 2027-02-28
    T-07 Secure analytics workspace :t07, 2027-01-04, 2027-03-31
    T-09 AI literacy programme :t09, 2027-01-04, 2027-03-31
    T-10 AI policy and inventory :t10, 2027-01-04, 2027-03-31
    section P2
    T-04 Decision log retention :t04, 2027-01-04, 2027-03-31
    T-03 Drift and fairness monitoring :t03, 2027-02-01, 2027-06-30
    T-05 CloudCo DORA contract :t05, 2027-02-01, 2027-06-30
    T-08 AI incidents in incident process :t08, 2027-03-01, 2027-06-30
    T-06 ScoreX due diligence and contract :t06, 2027-03-01, 2027-09-30
    T-11 FRIA and DPIA for ScoreX :active, t11, 2026-12-01, 2027-12-15
    section P3
    T-12 Fallback and exit plans :t12, 2027-04-01, 2027-09-30
    T-13 ScoreEngine v1 change gate :t13, 2027-09-01, 2027-11-01
    section Milestones
    AI Act high-risk duties apply :milestone, m1, 2027-12-02, 0d
    ScoreX go-live :milestone, m2, 2028-01-17, 0d
```

## Due by quarter

- **2027 Q1:** T-01 Human review on request, T-02 Reasons in rejection letters, T-04 Decision log retention, T-07 Secure analytics workspace, T-09 AI literacy programme, T-10 AI policy and inventory
- **2027 Q2:** T-03 Drift and fairness monitoring, T-05 CloudCo DORA contract, T-08 AI incidents in incident process
- **2027 Q3:** T-06 ScoreX due diligence and contract, T-12 Fallback and exit plans
- **2027 Q4:** T-13 ScoreEngine v1 change gate, T-11 FRIA and DPIA for ScoreX
````

---

### File: `docs/05-nis2-cyfun-bridge.md`

````markdown
# 5. Bridge: the same approach for a NIS2 client (CyFun or ISO 27001 route)

Lowland Credit Bank is a bank, so **DORA** governs its ICT risk and NIS2's security and reporting rules give way to it (*lex specialis*). Most Belgian clients of a GRC consultancy are NIS2 entities instead: hospitals, energy, transport, manufacturing, digital providers. This page shows that the method of this project carries over unchanged; only the regulatory "landing points" change.

## Belgian NIS2 in brief

- Belgium transposed NIS2 in the Law of 26 April 2024, applicable since 18 October 2024. The Centre for Cybersecurity Belgium (CCB) is the national authority.
- Entities are **essential** or **important**, depending on sector and size. Essential entities face proactive supervision and regular conformity assessments.
- To demonstrate compliance, the CCB offers two routes that give a **presumption of conformity**: the CyberFundamentals framework (CyFun®, assurance levels Basic, Important, Essential) verified or certified by an accredited body, or ISO/IEC 27001 certification.
- Significant incidents go to the CCB: early warning within 24 hours, incident notification within 72 hours, final report within one month (NIS2 Art. 23).
- For essential entities choosing ISO 27001, the CCB's April 2026 milestone required submitting the certification **scope, the Statement of Applicability and the latest internal audit report**, with full certification due by April 2027. Those are exactly the artefacts this project produces.

## Mapping: this project → DORA → NIS2

| Element of this project | DORA (this bank) | NIS2 (Directive (EU) 2022/2555) for a non-financial client |
|---|---|---|
| Management body approves and oversees (`42001-A.2.2`, `42001-A.3.2`) | Art. 5 | Art. 20 (management bodies approve measures, follow training, can be held liable) |
| One risk method and register ([3.1](03-risk/01-risk-methodology.md)) | Arts. 6, 8 | Art. 21(1) and 21(2)(a) risk analysis and security policies |
| Incident management and reporting (`27001-5.24`–`5.26`, `LCB-REG-01`) | Arts. 17–19, report to the NBB, which forwards to the ECB | Art. 21(2)(b) and Art. 23, report to the CCB (24 h / 72 h / 1 month) |
| Business continuity, backup, fallback (`27001-5.30`, `27001-8.13`, `LCB-REG-07`) | Arts. 11–12 | Art. 21(2)(c) |
| Supplier and cloud controls (`27001-5.19`–`5.23`, `42001-A.10.3`) | Arts. 28–30, register of information | Art. 21(2)(d) supply chain security (no register of information) |
| Change management, secure environments (`27001-8.31`, `27001-8.32`) | Art. 9 | Art. 21(2)(e) security in acquisition, development and maintenance |
| Measuring effectiveness (monitoring, internal audit) | Arts. 6(6), 24–25 | Art. 21(2)(f) |
| Training and AI literacy (`27001-6.3`, `42001-A.4.6`) | Art. 13(6) | Art. 21(2)(g) cyber hygiene and training |
| Access control and asset inventory (`27001-5.9`, `27001-8.3`) | Arts. 8–9 | Art. 21(2)(i) |
| Proving it to the authority | ECB and NBB supervision | CyFun® verification or certification, or ISO/IEC 27001 certification |

## What stays the same, whatever the regime

- Context, interested parties and scope (clause 4) come first.
- One risk method feeds a Statement of Applicability, a crosswalk and a treatment plan.
- The **AI Act** layer (inventory, classification, impact assessment) applies on top, independently of whether the client falls under DORA or NIS2.
- **GDPR** runs alongside: the AI impact assessment in this project links to the DPIA rather than replacing it.

## 🎓 Key takeaways

- First question with any new client: **which regime governs its cybersecurity?** DORA for financial entities, NIS2 for the sectors in its annexes, sometimes neither.
- The ISO/IEC 27001 deliverables (scope, SoA, internal audit) are also the currency for NIS2 conformity in Belgium.
- A good crosswalk lets one control set serve several regulations. That is the core value a GRC consultant brings.
````

---

### File: `docs/decision-log.md`

````markdown
# Decision log

Significant decisions that shape the management system, with their rationale. Recording them lets an auditor (or a future colleague) see *why* the system looks the way it does.

| ID | Decision | Date | Owner | Affects |
|---|---|---|---|---|
| D1 | License ScoreX from FinModel instead of building v2 in-house | Dec 2026 | Head of Retail Lending | Scope, AI inventory (AI-04), R-06, R-11 |
| D2 | Keep laptops out of scope; move model work into a secure analytics workspace inside the scope | Dec 2026 | CISO, Head of Data & AI | Scope, R-07, T-07 |
| D3 | Comply in full with AI Act deployer duties at ScoreX go-live, whatever transitional relief might be argued | Dec 2026 | Chief Risk Officer | R-06, R-10, T-06, T-11 |

## D1: Build or buy the replacement for ScoreEngine v1

- **Options:** (A) retrain a new model in-house, making the bank an AI Act provider and deployer; (B) license ScoreX as a SaaS service, making the bank a deployer. Full comparison in [the scope document](01-context/03-scope.md#d1-build-or-buy-the-replacement-for-scoreengine-v1).
- **Decision:** B.
- **Rationale:** smaller compliance surface for a 6-person ScoreEngine team (I-08); the provider carries conformity assessment, technical documentation and post-market monitoring; it shows the DORA ↔ AI Act ↔ supplier-control overlap that matters most to a bank.
- **Consequences:** FinModel becomes an ICT third-party provider supporting a critical function (DORA Arts. 28–30, register of information, exit plan). The bank must not rebrand, substantially modify or repurpose ScoreX, or it becomes the provider (AI Act Art. 25(1)). Control `42001-A.9.4` and treatment T-06 enforce this.

## D2: Laptops and the scope boundary

- **Problem:** in-scope production data sits on out-of-scope laptops (gap F-06).
- **Decision:** do not extend the scope to all laptops. Instead, provide a secure analytics workspace inside the scope with pseudonymised data, and block local copies.
- **Rationale:** cheaper and stronger than certifying the whole endpoint fleet; reduces both data-leak and data-poisoning risk.
- **Consequences:** treatment T-07; controls `27001-8.1`, `27001-8.3`, `27001-8.11`, `27001-8.31`, `42001-A.7.5`.

## D3: Conservative AI Act position for ScoreX

- **Context:** the AI Act has a transitional rule for high-risk systems placed on the market or put into service before the high-risk rules apply (Art. 111(2), dates revised by the Digital Omnibus on AI). Whether a vendor system already on the market before 2 Dec 2027 but first used by the bank in Q1 2028 benefits from it is a legal interpretation question.
- **Decision:** do not rely on it. The bank will meet all deployer duties (Arts. 26, 27, 86) from ScoreX go-live, and requires the provider's conformity evidence in the contract.
- **Rationale:** credit scoring is a supervisory priority; consumer credit law and GDPR already demand most of the same safeguards (human review, explanation); the cost of being wrong is high.
- **Open point for Legal:** confirm the interpretation of Art. 111(2) for ScoreX and for ScoreEngine v1 (see risk R-12).
````

---

### File: `data/facts.yaml`

````yaml
# Gaps observed in the (fictional) kickoff interview.
# Source: docs/01-context/01-client-profile.md. Every gap must be traced to at least one risk.
- id: F-01
  text: About 15% of loan applications are declined by the model alone, with no way to ask a person to review the decision
- id: F-02
  text: Rejection letters only say the application does not meet the bank's criteria
- id: F-03
  text: The model is validated once a year and nobody checks between validations for drift or unfairness
- id: F-04
  text: Credit analysts who should oversee the model have never been trained on AI
- id: F-05
  text: No AI policy and no list of the bank's AI systems
- id: F-06
  text: Data scientists copy real customer data to their laptops to train models
- id: F-07
  text: Credit decision logs are deleted after 90 days
- id: F-08
  text: The incident process covers outages and cyberattacks but not AI problems
- id: F-09
  text: The CloudCo contract (2021) has no audit rights and no exit plan
````

---

### File: `data/ai-systems.yaml`

````yaml
# AI system inventory (ISO/IEC 42001 A.4 resources and A.6 life cycle; feeds the DORA ICT asset inventory, Art. 8).
- id: AI-01
  name: ScoreEngine v1
  status: In production since 2023. Retirement planned for Q1 2028 when AI-04 goes live.
  purpose: Scores consumer loan and credit card applications (0 to 1,000) and recommends approve, refer or decline.
  business_owner: Head of Retail Lending
  technical_owner: Head of Data & AI
  technique: Gradient-boosted decision trees, built in-house
  inputs: Application form, core banking account history, Central Individual Credit Register result
  output_effect: Auto-approve (score 720 or more and loan up to EUR 15k), auto-decline (score below 480), otherwise referral to a credit analyst
  affected_persons: Consumer credit applicants (natural persons)
  hosting: Bank environment at CloudCo, EU region
  third_parties: [CloudCo]
  iso_scope: true
  ai_act:
    risk_class: High-risk (Annex III, point 5(b))
    role: Provider and deployer
    notes: Put into service before 2 Dec 2027, so the high-risk requirements apply only if it is significantly changed after that date (Art. 111(2)). Controlled by the change gate LCB-REG-06.

- id: AI-02
  name: FraudGuard
  status: In production since 2022
  purpose: Flags suspicious card transactions in real time for the fraud team.
  business_owner: Head of Payments
  technical_owner: Head of Data & AI
  technique: Anomaly detection plus supervised classifier, built in-house
  inputs: Card transaction stream, device and merchant data
  output_effect: Holds a transaction and alerts an analyst; the customer is contacted before any block becomes final
  affected_persons: Cardholders
  hosting: On premises, DC1 and DC2
  third_parties: []
  iso_scope: false
  ai_act:
    risk_class: Minimal risk (fraud detection is excluded from Annex III, point 5(b))
    role: Provider and deployer
    notes: Only the AI literacy duty (Art. 4) applies. Still covered by the bank-wide DORA framework and GDPR.

- id: AI-03
  name: Ask Lowland
  status: Live since 2025
  purpose: Generative-AI assistant in the mobile app and on the website, answering general product questions.
  business_owner: Head of Digital Channels
  technical_owner: Head of Digital Channels
  technique: Retrieval-augmented generation on a third-party general-purpose AI model (LLMCo, fictional) via API
  inputs: User questions, public product pages
  output_effect: Informational answers only. It must not assess eligibility or creditworthiness.
  affected_persons: App users and website visitors
  hosting: LLMCo API (EU) plus the bank's app and web platform
  third_parties: [LLMCo]
  iso_scope: false
  ai_act:
    risk_class: Limited risk (transparency obligations, Art. 50)
    role: Provider of the chatbot system (built under the bank's name); downstream user of LLMCo's general-purpose model
    notes: People must be told they are talking to an AI (Art. 50(1), applies since 2 Aug 2026). Machine-readable marking of generated content (Art. 50(2)) applies by 2 Dec 2026 for systems already on the market. If it ever started pre-assessing creditworthiness it would become high-risk.

- id: AI-04
  name: ScoreX (replaces ScoreEngine v1)
  status: Planned go-live Q1 2028 (decision D1)
  purpose: Same intended purpose as AI-01; the vendor's model scores applications and returns a score plus reason codes.
  business_owner: Head of Retail Lending
  technical_owner: Head of Data & AI (integration and monitoring)
  technique: Vendor machine-learning model delivered as a SaaS API by FinModel Ltd (Dublin, fictional)
  inputs: Same as AI-01, sent to the vendor API
  output_effect: Same decision bands as AI-01, recalibrated during acceptance testing
  affected_persons: Consumer credit applicants (natural persons)
  hosting: FinModel SaaS, EU region
  third_parties: [FinModel]
  iso_scope: true
  ai_act:
    risk_class: High-risk (Annex III, point 5(b))
    role: Deployer
    notes: The bank becomes a provider if it rebrands the system, substantially modifies it or changes its intended purpose (Art. 25(1)). Decision D3 - comply fully at go-live even if transitional relief might be argued.
````

---

### File: `data/risks.yaml`

````yaml
# Integrated risk register (ISMS + AIMS) for the retail credit decisioning service.
# Method: docs/03-risk/01-risk-methodology.md. Scores are likelihood x impact on 1-5 scales.
# domain: ISMS | AIMS | Both    treatment: reduce | accept | avoid | transfer

- id: R-01
  title: Applicants cannot get an effective human review of automated declines
  description: About 15% of applications are declined automatically and there is no defined way for an applicant to obtain human intervention, nor do credit analysts have the training or authority to challenge the model.
  domain: AIMS
  systems: [AI-01, AI-04]
  facts: [F-01, F-04]
  issues: [I-05, I-06]
  owner: Head of Retail Lending
  impact_driver: Regulatory and harm to individuals
  inherent: {likelihood: 5, impact: 4}
  treatment: reduce
  controls: [42001-A.9.2, 42001-A.3.2, 42001-A.8.2, 27001-6.3, 27001-5.31, LCB-REG-04]
  residual: {likelihood: 2, impact: 3}

- id: R-02
  title: Rejected applicants receive no meaningful explanation
  description: Rejection letters use a generic reason, so applicants cannot understand or contest the decision and the bank cannot show it meets its explanation duties.
  domain: AIMS
  systems: [AI-01, AI-04]
  facts: [F-02]
  issues: [I-05]
  owner: Head of Retail Lending
  impact_driver: Regulatory
  inherent: {likelihood: 5, impact: 3}
  treatment: reduce
  controls: [42001-A.8.5, 27001-5.34, 27001-5.31, LCB-REG-04]
  residual: {likelihood: 2, impact: 3}

- id: R-03
  title: Model drift or emerging bias goes undetected between validations
  description: The applicant population and economy change; without continuous monitoring, accuracy can degrade or outcomes can become unfair to a group for months before the next validation.
  domain: AIMS
  systems: [AI-01, AI-04]
  facts: [F-03]
  issues: [I-05]
  owner: Head of Data & AI
  impact_driver: Harm to individuals and credit losses
  inherent: {likelihood: 4, impact: 4}
  treatment: reduce
  controls: [42001-A.6.2.6, 42001-A.6.2.4, 42001-A.7.4, 42001-A.5.4, 42001-A.4.3, 27001-8.16]
  residual: {likelihood: 2, impact: 4}

- id: R-04
  title: Decision logs are too short-lived to reconstruct credit decisions
  description: Logs are deleted after 90 days, so complaints, audits and supervisory questions about older decisions cannot be answered with evidence.
  domain: Both
  systems: [AI-01, AI-04]
  facts: [F-07]
  issues: [I-01]
  owner: Head of IT Operations
  impact_driver: Regulatory
  inherent: {likelihood: 4, impact: 3}
  treatment: reduce
  controls: [42001-A.6.2.8, 27001-8.15, 27001-5.33]
  residual: {likelihood: 1, impact: 3}

- id: R-05
  title: CloudCo contract lacks DORA mandatory clauses
  description: The 2021 contract has no audit and access rights and no exit plan, and misses other DORA clauses such as incident support and termination rights, exposing the bank to supervisory findings and weak leverage in a crisis.
  domain: ISMS
  systems: [AI-01]
  facts: [F-09]
  issues: [I-02]
  owner: Chief Information Officer
  impact_driver: Regulatory
  inherent: {likelihood: 4, impact: 4}
  treatment: reduce
  controls: [27001-5.19, 27001-5.20, 27001-5.22, 27001-5.23, LCB-REG-02]
  residual: {likelihood: 2, impact: 3}

- id: R-06
  title: ScoreX is onboarded without adequate AI Act and DORA due diligence
  description: Follows from decision D1. The bank could sign and go live with a vendor high-risk system without checking the provider's conformity, without DORA contract terms and exit options, or could accidentally become the provider by retraining or rebranding it.
  domain: Both
  systems: [AI-04]
  facts: []
  issues: [I-01, I-02]
  owner: Head of Retail Lending
  impact_driver: Regulatory and harm to individuals
  inherent: {likelihood: 3, impact: 5}
  treatment: reduce
  controls: [42001-A.10.2, 42001-A.10.3, 42001-A.9.4, 42001-A.6.2.5, 42001-A.6.2.4, 27001-5.19, 27001-5.20, 27001-5.22, 27001-8.32, LCB-REG-02, LCB-REG-05]
  residual: {likelihood: 2, impact: 4}

- id: R-07
  title: Production customer data on laptops is leaked or training data is tampered with
  description: Copies of production data on data scientists' laptops could be stolen or lost, and uncontrolled local data makes training-data poisoning hard to detect.
  domain: Both
  systems: [AI-01]
  facts: [F-06]
  issues: [I-03, I-04]
  owner: Head of Data & AI
  impact_driver: Regulatory and reputation
  inherent: {likelihood: 4, impact: 4}
  treatment: reduce
  controls: [27001-8.1, 27001-8.3, 27001-8.11, 27001-8.31, 27001-5.34, 42001-A.4.3, 42001-A.7.5]
  residual: {likelihood: 2, impact: 3}

- id: R-08
  title: AI incidents are not detected, classified or reported in time
  description: Biased outcomes, model failure or poisoned data are not part of the incident taxonomy, so they may not be escalated, classified under DORA or reported to the AI provider.
  domain: Both
  systems: [AI-01, AI-04]
  facts: [F-08]
  issues: [I-04]
  owner: Chief Information Security Officer
  impact_driver: Regulatory
  inherent: {likelihood: 3, impact: 4}
  treatment: reduce
  controls: [27001-5.24, 27001-5.25, 27001-5.26, 27001-8.15, 27001-8.16, 42001-A.8.4, 42001-A.3.3, LCB-REG-01]
  residual: {likelihood: 2, impact: 3}

- id: R-09
  title: Credit analysts rubber-stamp model recommendations (automation bias)
  description: Untrained credit analysts tend to follow the score, so human oversight exists on paper only. The AI literacy duty already applies.
  domain: AIMS
  systems: [AI-01, AI-04]
  facts: [F-04]
  issues: [I-06]
  owner: Head of Retail Lending
  impact_driver: Harm to individuals
  inherent: {likelihood: 4, impact: 3}
  treatment: reduce
  controls: [27001-6.3, 42001-A.4.6, 42001-A.3.2, 42001-A.8.2]
  residual: {likelihood: 2, impact: 2}

- id: R-10
  title: No AI governance framework, so compliance cannot be demonstrated
  description: Without an AI policy, an inventory and an impact assessment process, the bank cannot show the supervisor how AI risk is managed, and the fundamental rights impact assessment for ScoreX may not be ready before go-live.
  domain: AIMS
  systems: [AI-01, AI-02, AI-03, AI-04]
  facts: [F-05]
  issues: [I-01, I-09]
  owner: Chief Risk Officer
  impact_driver: Regulatory
  inherent: {likelihood: 4, impact: 4}
  treatment: reduce
  controls: [42001-A.2.2, 42001-A.2.3, 42001-A.3.2, 42001-A.5.2, 42001-A.5.3, 42001-A.5.4, 42001-A.5.5, 27001-5.9, 27001-5.31, LCB-REG-03]
  residual: {likelihood: 2, impact: 3}

- id: R-11
  title: Outage at CloudCo or FinModel stops credit decisions
  description: The scoring service depends on one cloud provider today and a SaaS vendor tomorrow; an outage or sudden exit would halt online lending.
  domain: ISMS
  systems: [AI-01, AI-04]
  facts: []
  issues: [I-02, I-07]
  owner: Chief Information Officer
  impact_driver: Operational
  inherent: {likelihood: 3, impact: 3}
  treatment: reduce
  controls: [27001-5.30, 27001-8.13, 27001-5.23, 27001-5.22, 42001-A.4.5, LCB-REG-07]
  residual: {likelihood: 2, impact: 3}

- id: R-12
  title: A change to ScoreEngine v1 after 2 Dec 2027 triggers all high-risk obligations
  description: Follows from decision D1. v1 benefits from the AI Act transitional rule only while it is not significantly changed. An unplanned retrain or redesign before retirement would require full provider compliance, incl. conformity assessment.
  domain: AIMS
  systems: [AI-01]
  facts: []
  issues: [I-01]
  owner: Head of Data & AI
  impact_driver: Regulatory
  inherent: {likelihood: 2, impact: 4}
  treatment: reduce
  controls: [27001-8.32, LCB-REG-06]
  residual: {likelihood: 1, impact: 4}
````

---

### File: `data/controls.yaml`

````yaml
# Statement of Applicability slice.
# Labels are our own short descriptions, NOT the ISO control titles or text (ISO standards are copyrighted).
# status: Implemented | Partially implemented | Planned | Not applicable
# Bank-specific controls (LCB-REG-*) cover regulatory duties that no ISO control addresses on its own.

# ---------------- ISO/IEC 27001:2022 Annex A ----------------
- id: 27001-5.9
  source: ISO/IEC 27001
  label: Keep an inventory of information and related assets, with owners
  applicable: true
  justification: Needed to know which data, models and systems support credit decisions
  status: Partially implemented
  evidence: DORA ICT asset register exists; models and training datasets are missing
  dora: [Art. 8]
  ai_act: []
  other: []

- id: 27001-5.19
  source: ISO/IEC 27001
  label: Manage security risks arising from suppliers
  applicable: true
  justification: CloudCo hosts the ML platform; FinModel will provide the scoring model
  status: Partially implemented
  evidence: Third-party risk policy (2024, DORA-aligned)
  dora: [Art. 28]
  ai_act: []
  other: []

- id: 27001-5.20
  source: ISO/IEC 27001
  label: Put agreed security requirements into supplier contracts
  applicable: true
  justification: DORA prescribes mandatory contract clauses for ICT services
  status: Partially implemented
  evidence: CloudCo contract (2021) has no audit rights and no exit plan (F-09)
  dora: [Art. 30]
  ai_act: []
  other: [RTS (EU) 2024/1773]

- id: 27001-5.22
  source: ISO/IEC 27001
  label: Monitor, review and manage changes in supplier services
  applicable: true
  justification: Vendor model and cloud service change over time and must be monitored
  status: Partially implemented
  evidence: Annual supplier review for CloudCo only
  dora: [Art. 28]
  ai_act: [Art. 26(5)]
  other: []

- id: 27001-5.23
  source: ISO/IEC 27001
  label: Secure the acquisition, use and exit of cloud services
  applicable: true
  justification: ML platform and data pipelines run at CloudCo
  status: Partially implemented
  evidence: Cloud security baseline; no tested exit plan
  dora: [Art. 28, Art. 30]
  ai_act: []
  other: []

- id: 27001-5.24
  source: ISO/IEC 27001
  label: Plan incident management roles, procedures and playbooks
  applicable: true
  justification: Incidents on the credit service must be handled and reported
  status: Partially implemented
  evidence: DORA incident procedure (2024); no AI playbooks (F-08)
  dora: [Art. 17]
  ai_act: [Art. 26(5)]
  other: []

- id: 27001-5.25
  source: ISO/IEC 27001
  label: Assess events and decide whether they are incidents
  applicable: true
  justification: Classification decides if an event is a DORA major incident or an AI Act serious incident
  status: Partially implemented
  evidence: DORA classification matrix; AI events not in the taxonomy
  dora: [Art. 18]
  ai_act: [Art. 3(49)]
  other: [RTS (EU) 2024/1772]

- id: 27001-5.26
  source: ISO/IEC 27001
  label: Respond to incidents according to documented procedures
  applicable: true
  justification: Containment and recovery of the credit service
  status: Implemented
  evidence: Incident tickets and post-incident reports
  dora: [Art. 17, Art. 19]
  ai_act: [Art. 26(5)]
  other: []

- id: 27001-5.30
  source: ISO/IEC 27001
  label: Plan, test and maintain ICT readiness for business continuity
  applicable: true
  justification: Credit decisioning is a critical function for the bank
  status: Partially implemented
  evidence: BCP covers core banking; no manual fallback for credit decisions
  dora: [Art. 11, Art. 12]
  ai_act: []
  other: []

- id: 27001-5.31
  source: ISO/IEC 27001
  label: Identify and track legal, regulatory and contractual requirements
  applicable: true
  justification: DORA, AI Act, GDPR and consumer credit law all apply to the scope
  status: Partially implemented
  evidence: Compliance obligations register exists; AI Act and CCD2 not yet added
  dora: [Art. 6]
  ai_act: [Art. 26, Art. 27]
  other: [GDPR, CCD2]

- id: 27001-5.33
  source: ISO/IEC 27001
  label: Protect records against loss, tampering and early deletion
  applicable: true
  justification: Decision records support complaints, audits and supervisory requests
  status: Partially implemented
  evidence: Retention schedule; decision logs kept only 90 days (F-07)
  dora: []
  ai_act: [Art. 26(6)]
  other: [GDPR Art. 5(1)(e)]

- id: 27001-5.34
  source: ISO/IEC 27001
  label: Protect personal data and meet privacy obligations
  applicable: true
  justification: Scoring processes personal and financial data of applicants
  status: Partially implemented
  evidence: DPIA for ScoreEngine (2023), not updated for ScoreX
  dora: []
  ai_act: [Art. 26(9)]
  other: [GDPR Art. 22, GDPR Art. 35]

- id: 27001-6.3
  source: ISO/IEC 27001
  label: Run security awareness, education and training
  applicable: true
  justification: Staff operating and overseeing the system need relevant skills
  status: Partially implemented
  evidence: Annual security e-learning; no AI content (F-04)
  dora: [Art. 13(6)]
  ai_act: [Art. 4]
  other: []

- id: 27001-8.1
  source: ISO/IEC 27001
  label: Protect information on user endpoint devices
  applicable: true
  justification: Data scientists hold production data on laptops (F-06)
  status: Partially implemented
  evidence: Disk encryption and EDR; no restriction on local data copies
  dora: [Art. 9]
  ai_act: []
  other: []

- id: 27001-8.3
  source: ISO/IEC 27001
  label: Restrict access to information to what each role needs
  applicable: true
  justification: Training data contains personal and financial data
  status: Partially implemented
  evidence: Role-based access in core banking; broad access in the analytics zone
  dora: [Art. 9(4)(c)]
  ai_act: []
  other: []

- id: 27001-8.11
  source: ISO/IEC 27001
  label: Mask or pseudonymise data where full values are not needed
  applicable: true
  justification: Model training rarely needs direct identifiers
  status: Planned
  evidence: None yet
  dora: [Art. 9]
  ai_act: []
  other: [GDPR Art. 32]

- id: 27001-8.13
  source: ISO/IEC 27001
  label: Back up information and software and test restores
  applicable: true
  justification: Models, features and decision logs must be recoverable
  status: Implemented
  evidence: Backup policy; quarterly restore tests
  dora: [Art. 12]
  ai_act: []
  other: []

- id: 27001-8.15
  source: ISO/IEC 27001
  label: Produce, protect and retain logs of activities and events
  applicable: true
  justification: Logs are needed to detect incidents and to reconstruct credit decisions
  status: Partially implemented
  evidence: Central log platform; ScoreEngine decision logs kept 90 days (F-07)
  dora: [Art. 10]
  ai_act: [Art. 12, Art. 26(6)]
  other: [RTS (EU) 2024/1774]

- id: 27001-8.16
  source: ISO/IEC 27001
  label: Monitor systems for anomalous behaviour
  applicable: true
  justification: Unusual approval or decline patterns can signal attacks or model failure
  status: Partially implemented
  evidence: SOC monitoring of infrastructure; no business-level model monitoring
  dora: [Art. 10]
  ai_act: [Art. 26(5)]
  other: []

- id: 27001-8.30
  source: ISO/IEC 27001
  label: Direct and monitor outsourced system development
  applicable: false
  justification: No software development is outsourced within the scope. ScoreX is bought as a finished service and governed through supplier controls 5.19 to 5.23.
  status: Not applicable
  evidence: ""
  dora: []
  ai_act: []
  other: []

- id: 27001-8.31
  source: ISO/IEC 27001
  label: Separate development, test and production environments
  applicable: true
  justification: Model development currently touches production data (F-06)
  status: Partially implemented
  evidence: Separate environments for applications, not for analytics
  dora: [Art. 9]
  ai_act: []
  other: [RTS (EU) 2024/1774]

- id: 27001-8.32
  source: ISO/IEC 27001
  label: Control changes to systems through a formal process
  applicable: true
  justification: Model changes can alter decisions and the bank's AI Act position
  status: Partially implemented
  evidence: IT change process; model retraining not treated as a change
  dora: [Art. 9(4)(e), Art. 8(3)]
  ai_act: [Art. 25(1), Art. 111(2)]
  other: []

# ---------------- ISO/IEC 42001:2023 Annex A ----------------
- id: 42001-A.2.2
  source: ISO/IEC 42001
  label: Document an AI policy approved by top management
  applicable: true
  justification: Foundation for all AI governance; none exists (F-05)
  status: Planned
  evidence: None yet
  dora: [Art. 5]
  ai_act: [Art. 26(1)]
  other: []

- id: 42001-A.2.3
  source: ISO/IEC 42001
  label: Align the AI policy with other policies (security, risk, privacy)
  applicable: true
  justification: The AI policy must plug into the existing DORA ICT risk framework rather than duplicate it
  status: Planned
  evidence: None yet
  dora: [Art. 6]
  ai_act: []
  other: []

- id: 42001-A.3.2
  source: ISO/IEC 42001
  label: Define and assign AI roles and responsibilities
  applicable: true
  justification: Ownership of the model, oversight and validation must be explicit
  status: Partially implemented
  evidence: Model owner named; oversight role of credit analysts undefined
  dora: [Art. 5]
  ai_act: [Art. 26(2)]
  other: []

- id: 42001-A.3.3
  source: ISO/IEC 42001
  label: Provide a channel to report concerns about AI systems
  applicable: true
  justification: Staff and customers may spot unfair or wrong outcomes first
  status: Planned
  evidence: Whistleblowing channel exists but does not mention AI
  dora: []
  ai_act: [Art. 87]
  other: []

- id: 42001-A.4.3
  source: ISO/IEC 42001
  label: Document the data resources used by AI systems
  applicable: true
  justification: Data sources drive model behaviour and bias
  status: Partially implemented
  evidence: Feature list in model documentation; no data lineage
  dora: [Art. 8]
  ai_act: [Art. 26(4)]
  other: []

- id: 42001-A.4.5
  source: ISO/IEC 42001
  label: Document the system and computing resources AI systems depend on
  applicable: true
  justification: The scoring service depends on CloudCo and, later, FinModel
  status: Partially implemented
  evidence: Architecture diagram (2023)
  dora: [Art. 8, Art. 28]
  ai_act: []
  other: []

- id: 42001-A.4.6
  source: ISO/IEC 42001
  label: Ensure people working with AI have the needed competences
  applicable: true
  justification: Credit analysts, data scientists and managers need different AI skills
  status: Planned
  evidence: None yet (F-04)
  dora: [Art. 13(6)]
  ai_act: [Art. 4, Art. 26(2)]
  other: []

- id: 42001-A.5.2
  source: ISO/IEC 42001
  label: Define a process to assess the impacts of AI systems
  applicable: true
  justification: Required before deploying a system that decides on access to credit
  status: Planned
  evidence: None yet (F-05)
  dora: []
  ai_act: [Art. 27]
  other: [GDPR Art. 35]

- id: 42001-A.5.3
  source: ISO/IEC 42001
  label: Document and retain impact assessment results
  applicable: true
  justification: Results must be shown to the supervisor and kept up to date
  status: Planned
  evidence: Draft in docs/03-risk/03-ai-impact-assessment.md
  dora: []
  ai_act: [Art. 27(3)]
  other: []

- id: 42001-A.5.4
  source: ISO/IEC 42001
  label: Assess impacts on individuals and groups
  applicable: true
  justification: Applicants can be harmed by wrong or discriminatory decisions
  status: Planned
  evidence: Draft impact assessment
  dora: []
  ai_act: [Art. 27(1)]
  other: [CCD2]

- id: 42001-A.5.5
  source: ISO/IEC 42001
  label: Assess wider societal impacts
  applicable: true
  justification: Systematic exclusion from credit affects financial inclusion
  status: Planned
  evidence: Draft impact assessment
  dora: []
  ai_act: [Art. 27(1)]
  other: []

- id: 42001-A.6.2.4
  source: ISO/IEC 42001
  label: Verify and validate AI systems before and after release
  applicable: true
  justification: MRM validates v1; ScoreX needs acceptance testing on the bank's population
  status: Partially implemented
  evidence: MRM validation report 2025
  dora: []
  ai_act: [Art. 15, Art. 26(1)]
  other: [EBA/GL/2020/06]

- id: 42001-A.6.2.5
  source: ISO/IEC 42001
  label: Release AI systems through a documented deployment gate
  applicable: true
  justification: ScoreX go-live must not happen before legal and risk checks are complete
  status: Planned
  evidence: None yet
  dora: [Art. 8(3)]
  ai_act: [Art. 26(1), Art. 27]
  other: []

- id: 42001-A.6.2.6
  source: ISO/IEC 42001
  label: Monitor AI systems in operation (performance, drift, fairness)
  applicable: true
  justification: Model behaviour degrades as the applicant population changes
  status: Partially implemented
  evidence: Ad hoc monitoring notebooks (F-03)
  dora: [Art. 10]
  ai_act: [Art. 26(5)]
  other: []

- id: 42001-A.6.2.8
  source: ISO/IEC 42001
  label: Define which AI events are logged and for how long
  applicable: true
  justification: Each decision must be reconstructable (inputs, score, version, override)
  status: Partially implemented
  evidence: Logs exist; 90-day retention (F-07)
  dora: [Art. 10]
  ai_act: [Art. 12, Art. 26(6)]
  other: []

- id: 42001-A.7.4
  source: ISO/IEC 42001
  label: Define and check data quality requirements for AI
  applicable: true
  justification: Input data must be relevant and representative of applicants
  status: Partially implemented
  evidence: Data quality checks in pipelines; no representativeness checks
  dora: []
  ai_act: [Art. 26(4), Art. 10]
  other: []

- id: 42001-A.7.5
  source: ISO/IEC 42001
  label: Record where AI data comes from and how it was changed
  applicable: true
  justification: Provenance is needed to detect tampering or poisoning of training data
  status: Planned
  evidence: None yet
  dora: [Art. 9]
  ai_act: [Art. 10]
  other: []

- id: 42001-A.8.2
  source: ISO/IEC 42001
  label: Give users the documentation they need to use the AI system properly
  applicable: true
  justification: Credit analysts must understand scores, reason codes and limits
  status: Planned
  evidence: None yet
  dora: []
  ai_act: [Art. 13, Art. 14]
  other: []

- id: 42001-A.8.4
  source: ISO/IEC 42001
  label: Communicate AI incidents to the people who need to know
  applicable: true
  justification: Provider, supervisor and affected applicants may need to be informed
  status: Planned
  evidence: None yet
  dora: [Art. 14, Art. 19]
  ai_act: [Art. 26(5), Art. 73]
  other: []

- id: 42001-A.8.5
  source: ISO/IEC 42001
  label: Inform affected people about the AI system and its decisions
  applicable: true
  justification: Applicants have rights to information and explanation
  status: Partially implemented
  evidence: Privacy notice mentions automated decisions; letters are generic (F-02)
  dora: []
  ai_act: [Art. 26(11), Art. 86]
  other: [CCD2 Art. 18, GDPR Arts. 13-15, GDPR Art. 22]

- id: 42001-A.9.2
  source: ISO/IEC 42001
  label: Define processes for responsible use, incl. human oversight
  applicable: true
  justification: 15% of applications are declined with no human involved (F-01)
  status: Planned
  evidence: None yet
  dora: []
  ai_act: [Art. 14, Art. 26(1), Art. 26(2)]
  other: [GDPR Art. 22(3)]

- id: 42001-A.9.4
  source: ISO/IEC 42001
  label: Use the AI system only for its intended purpose
  applicable: true
  justification: Using ScoreX outside the provider's intended purpose would make the bank a provider
  status: Planned
  evidence: None yet
  dora: []
  ai_act: [Art. 25(1), Art. 26(1)]
  other: []

- id: 42001-A.10.2
  source: ISO/IEC 42001
  label: Split AI responsibilities clearly between the bank and its suppliers
  applicable: true
  justification: Provider and deployer duties differ and must be written down
  status: Planned
  evidence: None yet
  dora: [Art. 30]
  ai_act: [Art. 25]
  other: []

- id: 42001-A.10.3
  source: ISO/IEC 42001
  label: Select and manage AI suppliers in line with responsible AI
  applicable: true
  justification: ScoreX is a high-risk system supplied by a third party
  status: Planned
  evidence: None yet
  dora: [Art. 28, Art. 29, Art. 30]
  ai_act: [Art. 26(1), Art. 47, Art. 48, Art. 49]
  other: []

- id: 42001-A.10.4
  source: ISO/IEC 42001
  label: Consider the needs of customers of the bank's AI products
  applicable: false
  justification: The bank does not supply AI systems or AI services to customers in this scope. Loan applicants are people affected by the system (AI subjects), covered by A.5.4 and A.8.5.
  status: Not applicable
  evidence: ""
  dora: []
  ai_act: []
  other: []

# ---------------- Bank-specific regulatory controls ----------------
- id: LCB-REG-01
  source: Lowland Credit Bank
  label: Classify major ICT incidents, incl. AI-caused ones, and report them within DORA deadlines (to the NBB, which forwards them to the ECB)
  applicable: true
  justification: ISO incident controls do not prescribe regulatory timelines or templates
  status: Partially implemented
  evidence: DORA reporting procedure; AI scenarios missing
  dora: [Art. 18, Art. 19]
  ai_act: []
  other: [RTS (EU) 2024/1772, ITS (EU) 2025/302]

- id: LCB-REG-02
  source: Lowland Credit Bank
  label: Maintain and report the DORA register of information for all ICT third-party arrangements
  applicable: true
  justification: Regulatory reporting format not covered by ISO supplier controls
  status: Partially implemented
  evidence: Register submitted 2025 and 2026; FinModel to be added
  dora: [Art. 28(3)]
  ai_act: []
  other: [ITS (EU) 2024/2956]

- id: LCB-REG-03
  source: Lowland Credit Bank
  label: Perform a fundamental rights impact assessment before first use and notify the results to the market surveillance authority
  applicable: true
  justification: Explicit AI Act duty for deployers of credit-scoring systems
  status: Planned
  evidence: Draft FRIA
  dora: []
  ai_act: [Art. 27]
  other: [GDPR Art. 35]

- id: LCB-REG-04
  source: Lowland Credit Bank
  label: Give applicants an explanation and human review of automated credit decisions on request
  applicable: true
  justification: Required now by consumer credit law and GDPR, and by the AI Act from Dec 2027
  status: Planned
  evidence: None yet
  dora: []
  ai_act: [Art. 26(11), Art. 86]
  other: [CCD2 Art. 18, GDPR Art. 22(3)]

- id: LCB-REG-05
  source: Lowland Credit Bank
  label: Check the provider's conformity evidence before go-live (declaration of conformity, CE marking, EU registration, instructions for use)
  applicable: true
  justification: Good practice for a deployer; supports use in line with instructions
  status: Planned
  evidence: None yet
  dora: []
  ai_act: [Art. 13, Art. 26(1), Art. 47, Art. 48, Art. 49]
  other: []

- id: LCB-REG-06
  source: Lowland Credit Bank
  label: Change gate for ScoreEngine v1 - assess every change after 2 Dec 2027 for significance under the AI Act transitional rule
  applicable: true
  justification: A significant change would trigger all high-risk requirements for a system due for retirement
  status: Planned
  evidence: None yet
  dora: []
  ai_act: [Art. 25(1), Art. 111(2)]
  other: []

- id: LCB-REG-07
  source: Lowland Credit Bank
  label: Maintain exit plans for CloudCo and FinModel and a manual fallback for credit decisions
  applicable: true
  justification: DORA requires exit strategies for ICT services supporting critical functions
  status: Planned
  evidence: None yet
  dora: [Art. 11, Art. 28(8)]
  ai_act: []
  other: []
````

---

### File: `data/treatments.yaml`

````yaml
# Risk treatment plan (ISO/IEC 27001 and 42001 clause 6.1.3).
# short: label for the timeline chart (no colons)
# priority: P1 = legal duty already applies or critical risk; P2 = needed before ScoreX go-live; P3 = improvement
- id: T-01
  short: Human review on request
  start: 2027-01-04
  action: Define a "human review on request" process for automated declines, with a response time, and give credit analysts authority to overturn the model
  risks: [R-01]
  controls: [42001-A.9.2, 42001-A.3.2, LCB-REG-04]
  owner: Head of Retail Lending
  due: 2027-02-28
  priority: P1
  status: Not started

- id: T-02
  short: Reasons in rejection letters
  start: 2027-01-04
  action: Replace generic rejection letters with the main reasons for the decision, generated from the model's reason codes, and an explanation on request
  risks: [R-02]
  controls: [42001-A.8.5, 27001-5.34, LCB-REG-04]
  owner: Head of Retail Lending
  due: 2027-02-28
  priority: P1
  status: Not started

- id: T-03
  short: Drift and fairness monitoring
  start: 2027-02-01
  action: Set up monthly drift and fairness monitoring with thresholds that escalate to Model Risk Management
  risks: [R-03]
  controls: [42001-A.6.2.6, 42001-A.7.4, 27001-8.16]
  owner: Head of Data & AI
  due: 2027-06-30
  priority: P2
  status: Not started

- id: T-04
  short: Decision log retention
  start: 2027-01-04
  action: Extend decision log retention to at least six months, aligned with the bank's record retention schedule, and make logs tamper-evident
  risks: [R-04]
  controls: [27001-8.15, 42001-A.6.2.8, 27001-5.33]
  owner: Head of IT Operations
  due: 2027-03-31
  priority: P2
  status: Not started

- id: T-05
  short: CloudCo DORA contract
  start: 2027-02-01
  action: Renegotiate the CloudCo contract to add audit and access rights, an exit plan and the other DORA mandatory clauses, and update the register of information
  risks: [R-05]
  controls: [27001-5.20, 27001-5.23, LCB-REG-02]
  owner: Chief Information Officer
  due: 2027-06-30
  priority: P2
  status: Not started

- id: T-06
  short: ScoreX due diligence and contract
  start: 2027-03-01
  action: Run ScoreX due diligence before signing - DORA pre-contract and concentration assessment, DORA contract clauses incl. exit, provider conformity evidence, acceptance testing on the bank's population, and a ban on rebranding or unapproved retraining
  risks: [R-06]
  controls: [42001-A.10.3, 42001-A.10.2, 42001-A.6.2.4, 27001-5.20, LCB-REG-05]
  owner: Head of Retail Lending
  due: 2027-09-30
  priority: P2
  status: Not started

- id: T-07
  short: Secure analytics workspace
  start: 2027-01-04
  action: Move model development to a secure analytics workspace with pseudonymised data, block local copies and delete existing ones
  risks: [R-07]
  controls: [27001-8.31, 27001-8.11, 27001-8.1, 27001-8.3, 42001-A.7.5]
  owner: Chief Information Security Officer
  due: 2027-03-31
  priority: P1
  status: Not started

- id: T-08
  short: AI incidents in incident process
  start: 2027-03-01
  action: Add AI incidents to the incident taxonomy and playbooks, map them to DORA classification and to AI Act serious incidents, and run a tabletop exercise
  risks: [R-08]
  controls: [27001-5.24, 27001-5.25, 42001-A.8.4, LCB-REG-01]
  owner: Chief Information Security Officer
  due: 2027-06-30
  priority: P2
  status: Not started

- id: T-09
  short: AI literacy programme
  start: 2027-01-04
  action: Launch an AI literacy programme for the management body, credit analysts (incl. automation bias and overrides) and IT and risk staff, and track completion
  risks: [R-09]
  controls: [27001-6.3, 42001-A.4.6]
  owner: Head of HR
  due: 2027-03-31
  priority: P1
  status: Not started

- id: T-10
  short: AI policy and inventory
  start: 2027-01-04
  action: Adopt an AI policy approved by the Board, an AI inventory linked to the DORA ICT asset register, and an impact assessment procedure
  risks: [R-10]
  controls: [42001-A.2.2, 42001-A.2.3, 27001-5.9, 42001-A.5.2]
  owner: Chief Risk Officer
  due: 2027-03-31
  priority: P1
  status: Not started

- id: T-11
  short: FRIA and DPIA for ScoreX
  start: 2026-12-01
  action: Finalise the fundamental rights impact assessment for ScoreX, update the DPIA and notify the market surveillance authority before first use
  risks: [R-10]
  controls: [LCB-REG-03, 42001-A.5.3, 42001-A.5.4]
  owner: Chief Risk Officer
  due: 2027-12-15
  priority: P2
  status: In progress

- id: T-12
  short: Fallback and exit plans
  start: 2027-04-01
  action: Write and test a manual fallback procedure for credit decisions and exit plans for CloudCo and FinModel
  risks: [R-11]
  controls: [LCB-REG-07, 27001-5.30]
  owner: Chief Information Officer
  due: 2027-09-30
  priority: P3
  status: Not started

- id: T-13
  short: ScoreEngine v1 change gate
  start: 2027-09-01
  action: Introduce a change gate for ScoreEngine v1 from 1 Nov 2027 - only emergency fixes, each assessed by MRM and Legal against the AI Act transitional rule
  risks: [R-12]
  controls: [LCB-REG-06, 27001-8.32]
  owner: Head of Data & AI
  due: 2027-11-01
  priority: P3
  status: Not started
````

---

### File: `data/regulations.yaml`

````yaml
# Article titles (short descriptions in our own words) used by the crosswalk.
# Articles listed here but not referenced by any control are shown as "not covered by this slice".
dora:
  name: DORA - Regulation (EU) 2022/2554
  articles:
    5: Governance and organisation (management body responsibility)
    6: ICT risk management framework
    8: Identification of functions, assets and dependencies
    9: Protection and prevention
    10: Detection of anomalous activities
    11: Response and recovery, ICT business continuity
    12: Backup, restoration and recovery
    13: Learning and evolving, training
    14: Communication
    17: ICT-related incident management process
    18: Classification of incidents and cyber threats
    19: Reporting of major ICT-related incidents
    24: General requirements for resilience testing
    25: Testing of ICT tools and systems
    26: Threat-led penetration testing (TLPT)
    28: ICT third-party risk - general principles, register, exit
    29: ICT concentration risk assessment
    30: Key contractual provisions
ai_act:
  name: EU AI Act - Regulation (EU) 2024/1689, as amended by the Digital Omnibus on AI
  articles:
    3: Definitions (incl. serious incident)
    4: AI literacy
    9: Risk management system (provider)
    10: Data and data governance (provider)
    12: Record-keeping, automatic logs (provider)
    13: Transparency and instructions for use for deployers
    14: Human oversight
    15: Accuracy, robustness and cybersecurity
    25: Responsibilities along the AI value chain
    26: Obligations of deployers of high-risk AI systems
    27: Fundamental rights impact assessment
    47: EU declaration of conformity
    48: CE marking
    49: Registration in the EU database
    50: Transparency for certain AI systems (chatbots, generated content)
    72: Post-market monitoring (provider)
    73: Reporting of serious incidents (provider)
    86: Right to explanation of individual decision-making
    87: Reporting of infringements
    111: AI systems already on the market or in service
````

---

### File: `scripts/grc.py`

````python
#!/usr/bin/env python3
"""GRC as code for the Lowland Credit Bank integrated management system (ISMS + AIMS).

The YAML files in data/ are the single source of truth. This script checks that they
are consistent (traceability from facts to risks to controls to actions) and generates
the Markdown views in docs/.

Usage:
  python scripts/grc.py validate   # check the registers for consistency
  python scripts/grc.py build      # regenerate the Markdown views in docs/
  python scripts/grc.py check      # validate, then fail if the generated docs are stale (CI)
"""
from __future__ import annotations

import argparse
import datetime as dt
import re
import sys
from collections import Counter, defaultdict
from pathlib import Path

import yaml

ROOT = Path(__file__).resolve().parent.parent
DATA = ROOT / "data"
DOCS = ROOT / "docs"

RISK_APPETITE = 9  # highest residual score accepted without Executive Committee sign-off
STATUSES = ["Implemented", "Partially implemented", "Planned", "Not applicable"]
SOURCES = ["ISO/IEC 27001", "ISO/IEC 42001", "Lowland Credit Bank"]
DOMAINS = {"ISMS", "AIMS", "Both"}
TREATMENTS = {"reduce", "accept", "avoid", "transfer"}
PRIORITIES = ["P1", "P2", "P3"]
GENERATED = "<!-- GENERATED by scripts/grc.py from data/*.yaml. Edit the YAML, not this file. -->"
MILESTONES = [
    ("AI Act high-risk duties apply", "2027-12-02"),
    ("ScoreX go-live", "2028-01-17"),
]


# --------------------------------------------------------------------------- helpers
def load_all() -> dict:
    names = ("facts", "ai-systems", "controls", "risks", "treatments", "regulations")
    out = {}
    for name in names:
        with open(DATA / f"{name}.yaml", encoding="utf-8") as f:
            out[name] = yaml.safe_load(f)
    return out


def score(x: dict) -> int:
    return x["likelihood"] * x["impact"]


def band(s: int) -> str:
    if s >= 20:
        return "Critical"
    if s >= 10:
        return "High"
    if s >= 5:
        return "Medium"
    return "Low"


def art_num(ref: str) -> int | None:
    m = re.match(r"Art\. (\d+)", ref)
    return int(m.group(1)) if m else None


def ref_key(ref: str) -> tuple:
    return tuple(int(x) for x in re.findall(r"\d+", ref))


def as_date(value) -> dt.date:
    if isinstance(value, dt.date):
        return value
    return dt.date.fromisoformat(str(value))


def quarter(d: dt.date) -> str:
    return f"{d.year} Q{(d.month - 1) // 3 + 1}"


def table(headers: list[str], rows: list[list]) -> str:
    lines = ["| " + " | ".join(headers) + " |", "|" + "|".join("---" for _ in headers) + "|"]
    for row in rows:
        lines.append("| " + " | ".join(str(c) if c not in (None, "") else "—" for c in row) + " |")
    return "\n".join(lines)


def fmt_score(x: dict) -> str:
    s = score(x)
    return f"{x['likelihood']}×{x['impact']} = **{s}** {band(s)}"


def join(items) -> str:
    items = list(items)
    return ", ".join(items) if items else "—"


def index(d: dict):
    controls = {c["id"]: c for c in d["controls"]}
    risks = {r["id"]: r for r in d["risks"]}
    control_risks = defaultdict(list)
    for r in d["risks"]:
        for cid in r["controls"]:
            control_risks[cid].append(r["id"])
    risk_actions = defaultdict(list)
    for t in d["treatments"]:
        for rid in t["risks"]:
            risk_actions[rid].append(t["id"])
    return controls, risks, control_risks, risk_actions


# --------------------------------------------------------------------------- validation
def validate(d: dict) -> list[str]:
    errors: list[str] = []
    err = errors.append

    for name in ("facts", "ai-systems", "controls", "risks", "treatments"):
        for item_id, n in Counter(x["id"] for x in d[name]).items():
            if n > 1:
                err(f"{name}: duplicate id {item_id}")

    def no_pipes(obj, where):
        if isinstance(obj, str) and "|" in obj:
            err(f"{where}: '|' breaks Markdown tables")
        elif isinstance(obj, dict):
            for k, v in obj.items():
                no_pipes(v, f"{where}.{k}")
        elif isinstance(obj, list):
            for i, v in enumerate(obj):
                no_pipes(v, f"{where}[{i}]")

    for name in ("facts", "ai-systems", "controls", "risks", "treatments"):
        no_pipes(d[name], name)

    facts = {f["id"] for f in d["facts"]}
    systems = {s["id"] for s in d["ai-systems"]}
    controls, risks, control_risks, risk_actions = index(d)
    regs = d["regulations"]

    # Controls (Statement of Applicability)
    for c in d["controls"]:
        cid = c["id"]
        if c["source"] not in SOURCES:
            err(f"{cid}: unknown source '{c['source']}'")
        if c["status"] not in STATUSES:
            err(f"{cid}: unknown status '{c['status']}'")
        if not c.get("justification"):
            err(f"{cid}: every SoA entry needs a justification")
        if c["applicable"] and c["status"] == "Not applicable":
            err(f"{cid}: applicable control cannot have status 'Not applicable'")
        if not c["applicable"] and c["status"] != "Not applicable":
            err(f"{cid}: excluded control must have status 'Not applicable'")
        for field, reg in (("dora", "dora"), ("ai_act", "ai_act")):
            for ref in c[field]:
                n = art_num(ref)
                if n is None:
                    err(f"{cid}: cannot parse article reference '{ref}'")
                elif n not in regs[reg]["articles"]:
                    err(f"{cid}: {ref} has no title in data/regulations.yaml ({reg})")

    # Risks
    for r in d["risks"]:
        rid = r["id"]
        if r["domain"] not in DOMAINS:
            err(f"{rid}: domain must be one of {sorted(DOMAINS)}")
        if r["treatment"] not in TREATMENTS:
            err(f"{rid}: treatment must be one of {sorted(TREATMENTS)}")
        for part in ("inherent", "residual"):
            for axis in ("likelihood", "impact"):
                v = r[part][axis]
                if not (isinstance(v, int) and 1 <= v <= 5):
                    err(f"{rid}: {part} {axis} must be an integer from 1 to 5")
        if score(r["residual"]) > score(r["inherent"]):
            err(f"{rid}: residual score is higher than inherent score")
        if score(r["residual"]) > RISK_APPETITE and r["treatment"] != "accept":
            err(f"{rid}: residual score {score(r['residual'])} exceeds the appetite ({RISK_APPETITE}); "
                "add treatment or record a formal acceptance")
        for f in r["facts"]:
            if f not in facts:
                err(f"{rid}: unknown fact {f}")
        for s in r["systems"]:
            if s not in systems:
                err(f"{rid}: unknown AI system {s}")
        for i in r["issues"]:
            if not re.fullmatch(r"I-\d{2}", i):
                err(f"{rid}: issue id '{i}' should look like I-01")
        if r["treatment"] == "reduce" and not r["controls"]:
            err(f"{rid}: a risk being reduced needs at least one control")
        for cid in r["controls"]:
            if cid not in controls:
                err(f"{rid}: unknown control {cid}")
            elif not controls[cid]["applicable"]:
                err(f"{rid}: control {cid} is marked not applicable in the SoA")
        if r["treatment"] == "reduce" and not risk_actions.get(rid):
            err(f"{rid}: no treatment action in data/treatments.yaml")

    # Traceability
    traced = {f for r in d["risks"] for f in r["facts"]}
    for f in sorted(facts - traced):
        err(f"{f}: gap is not traced to any risk")
    for c in d["controls"]:
        if c["applicable"] and not control_risks.get(c["id"]):
            err(f"{c['id']}: applicable control does not treat any risk in this slice")

    # Treatments
    for t in d["treatments"]:
        tid = t["id"]
        if t["priority"] not in PRIORITIES:
            err(f"{tid}: priority must be one of {PRIORITIES}")
        if ":" in t["short"]:
            err(f"{tid}: short label must not contain ':' (breaks the timeline chart)")
        try:
            if as_date(t["start"]) > as_date(t["due"]):
                err(f"{tid}: start date is after due date")
        except ValueError as e:
            err(f"{tid}: bad date ({e})")
        linked = set()
        for rid in t["risks"]:
            if rid not in risks:
                err(f"{tid}: unknown risk {rid}")
            else:
                linked |= set(risks[rid]["controls"])
        for cid in t["controls"]:
            if cid not in controls:
                err(f"{tid}: unknown control {cid}")
            elif cid not in linked:
                err(f"{tid}: control {cid} does not treat any of the action's risks")
    return errors


# --------------------------------------------------------------------------- generators
def gen_inventory(d: dict) -> str:
    out = [
        "# 2.1 AI system inventory",
        "",
        GENERATED,
        "",
        "**Covers:** ISO/IEC 42001 clause 4.1 (roles) and Annex A.4 (documenting AI resources); feeds the DORA "
        "ICT asset inventory (Art. 8). Classification reasoning: [02-ai-act-classification.md](02-ai-act-classification.md).",
        "",
        table(
            ["ID", "System", "Status", "AI Act class", "Bank's AI Act role", "In ISO scope"],
            [[s["id"], f"**{s['name']}**", s["status"], s["ai_act"]["risk_class"], s["ai_act"]["role"],
              "Yes" if s["iso_scope"] else "No"] for s in d["ai-systems"]],
        ),
        "",
    ]
    for s in d["ai-systems"]:
        out += [
            f"## {s['id']} — {s['name']}",
            "",
            table(["Field", "Value"], [
                ["Purpose", s["purpose"]],
                ["Business owner", s["business_owner"]],
                ["Technical owner", s["technical_owner"]],
                ["Technique", s["technique"]],
                ["Inputs", s["inputs"]],
                ["Effect of the output", s["output_effect"]],
                ["Affected persons", s["affected_persons"]],
                ["Hosting", s["hosting"]],
                ["ICT third parties", join(s["third_parties"])],
                ["AI Act notes", s["ai_act"]["notes"]],
            ]),
            "",
        ]
    return "\n".join(out)


def heat_map(d: dict, part: str) -> str:
    cells = defaultdict(list)
    for r in d["risks"]:
        cells[(r[part]["likelihood"], r[part]["impact"])].append(r["id"])
    rows = []
    for impact in range(5, 0, -1):
        rows.append([f"**Impact {impact}**"] + [
            " ".join(cells.get((lik, impact), [])) or " " for lik in range(1, 6)])
    return table(["", "L1", "L2", "L3", "L4", "L5"], rows)


def gen_risk_register(d: dict) -> str:
    controls, _, _, risk_actions = index(d)
    bands = ["Critical", "High", "Medium", "Low"]
    inh = Counter(band(score(r["inherent"])) for r in d["risks"])
    res = Counter(band(score(r["residual"])) for r in d["risks"])
    out = [
        "# 3.2 Risk register",
        "",
        GENERATED,
        "",
        "**Covers:** ISO/IEC 27001 and ISO/IEC 42001 clauses 6.1.2 (risk assessment) and 8.2; DORA Arts. 6 and 8. "
        f"Method and scales: [01-risk-methodology.md](01-risk-methodology.md). Risk appetite: residual score ≤ {RISK_APPETITE}.",
        "",
        "## Summary",
        "",
        table(["Band", "Inherent (before treatment)", "Residual (after planned treatment)"],
              [[b, inh.get(b, 0), res.get(b, 0)] for b in bands] +
              [["**Total**", len(d["risks"]), len(d["risks"])]]),
        "",
        "## Heat maps",
        "",
        "Likelihood (L) runs left to right, impact top to bottom.",
        "",
        "**Inherent**",
        "",
        heat_map(d, "inherent"),
        "",
        "**Residual**",
        "",
        heat_map(d, "residual"),
        "",
        "## Register",
        "",
        table(["ID", "Risk", "Domain", "Owner", "Inherent", "Treatment", "Residual", "Gaps"],
              [[r["id"], r["title"], r["domain"], r["owner"], fmt_score(r["inherent"]), r["treatment"],
                fmt_score(r["residual"]), join(r["facts"])] for r in d["risks"]]),
        "",
        "## Risk details",
        "",
    ]
    for r in d["risks"]:
        out += [
            f"### {r['id']} — {r['title']}",
            "",
            r["description"],
            "",
            f"- **AI systems:** {join(r['systems'])}",
            f"- **Context issues:** {join(r['issues'])} · **Gaps:** {join(r['facts'])}",
            f"- **Impact driver:** {r['impact_driver']}",
            f"- **Inherent:** {fmt_score(r['inherent'])} → **Residual:** {fmt_score(r['residual'])}",
            f"- **Treatment actions:** {join(risk_actions.get(r['id'], []))}",
            "- **Controls:**",
        ]
        out += [f"  - `{cid}` {controls[cid]['label']}" for cid in r["controls"]]
        out.append("")
    return "\n".join(out)


def gen_soa(d: dict) -> str:
    _, _, control_risks, _ = index(d)
    out = [
        "# 4.1 Statement of Applicability (slice)",
        "",
        GENERATED,
        "",
        "**Covers:** ISO/IEC 27001 and ISO/IEC 42001 clause 6.1.3 d). A full SoA lists **every** Annex A control "
        "(93 in ISO/IEC 27001:2022, 38 in ISO/IEC 42001:2023) with a justification for inclusion or exclusion. "
        "This slice lists the controls selected to treat the risks in the [risk register](../03-risk/02-risk-register.md), "
        "plus two exclusions as examples of how to justify one. Physical controls (ISO/IEC 27001 7.1 to 7.14) are not "
        "repeated here: the data centres that host the in-scope applications are covered by the bank's existing "
        "certificate for data-centre operations (see the scope). Descriptions are written in our own words; "
        "the ISO text is not reproduced.",
        "",
        "## Summary",
        "",
    ]
    rows = []
    for src in SOURCES:
        cs = [c for c in d["controls"] if c["source"] == src]
        cnt = Counter(c["status"] for c in cs)
        rows.append([src] + [cnt.get(s, 0) for s in STATUSES] + [len(cs)])
    out += [table(["Source"] + STATUSES + ["Total"], rows), ""]
    titles = {
        "ISO/IEC 27001": "ISO/IEC 27001:2022 Annex A",
        "ISO/IEC 42001": "ISO/IEC 42001:2023 Annex A",
        "Lowland Credit Bank": "Bank-specific regulatory controls",
    }
    for src in SOURCES:
        out += [f"## {titles[src]}", ""]
        if src == "Lowland Credit Bank":
            out += ["ISO allows an organisation to add its own controls. These cover regulatory duties that "
                    "no single Annex A control addresses.", ""]
        out += [table(
            ["Control", "What it requires (own words)", "Applicable", "Justification", "Status", "Treats", "Evidence"],
            [[f"`{c['id']}`", c["label"], "Yes" if c["applicable"] else "No", c["justification"], c["status"],
              join(control_risks.get(c["id"], [])), c["evidence"]]
             for c in d["controls"] if c["source"] == src]), ""]
    return "\n".join(out)


def gen_crosswalk(d: dict) -> str:
    _, _, control_risks, _ = index(d)
    regs = d["regulations"]
    applicable = [c for c in d["controls"] if c["applicable"]]
    out = [
        "# 4.2 Crosswalk: controls ↔ DORA ↔ EU AI Act",
        "",
        GENERATED,
        "",
        "One control, several obligations: this is where an integrated management system saves effort. "
        "Each applicable control from the [SoA](01-statement-of-applicability.md) is mapped to the DORA and "
        "AI Act articles it helps to meet. A mapping means the control **contributes evidence** for the article; "
        "it does not mean the article is fully met by that control alone.",
        "",
        "## By control",
        "",
        table(["Control", "What it requires (own words)", "DORA", "EU AI Act", "Other", "Treats"],
              [[f"`{c['id']}`", c["label"], join(c["dora"]), join(c["ai_act"]), join(c["other"]),
                join(control_risks.get(c["id"], []))] for c in applicable]),
        "",
    ]
    for key, heading in (("dora", "DORA coverage"), ("ai_act", "EU AI Act coverage")):
        by_art = defaultdict(list)
        for c in applicable:
            for ref in c[key]:
                by_art[art_num(ref)].append((ref, c["id"]))
        rows = []
        for n, title in sorted(regs[key]["articles"].items()):
            hits = sorted(by_art.get(n, []), key=lambda x: (ref_key(x[0]), x[1]))
            cell = ", ".join(f"`{cid}`" + (f" ({ref.replace('Art. ', '')})" if ref != f"Art. {n}" else "")
                             for ref, cid in hits)
            rows.append([f"Art. {n}", title, cell or "*Not covered by this slice*"])
        out += [f"## {heading}", "", f"*{regs[key]['name']}*", "", table(["Article", "Topic", "Controls"], rows), ""]

    both = [c for c in applicable if c["dora"] and c["ai_act"]]
    iso_only = join(f"`{c['id']}`" for c in applicable if not c["dora"] and not c["ai_act"])
    out += [
        "## What the mapping shows",
        "",
        f"- **{len(both)} of {len(applicable)} applicable controls serve DORA and the AI Act at the same time**: "
        + join(f"`{c['id']}`" for c in both) + ".",
        f"- **{len([c for c in applicable if c['source'] == 'Lowland Credit Bank'])} bank-specific controls** were "
        "needed because ISO controls describe *how to manage* a topic but not the *regulatory deliverable* "
        "(major incident report to the supervisor, register of information, FRIA notification, explanation to applicants).",
    ]
    if iso_only != "—":
        out.append(f"- **Controls with no DORA or AI Act link (ISO-only good practice):** {iso_only}.")
    out += [
        "- Articles marked *Not covered by this slice* are outside the credit-decisioning slice "
        "(e.g. DORA resilience testing, AI Act chatbot transparency for Ask Lowland) and stay on the bank-wide roadmap.",
        "",
    ]
    return "\n".join(out)


def gen_treatment_plan(d: dict) -> str:
    out = [
        "# 4.3 Risk treatment plan",
        "",
        GENERATED,
        "",
        "**Covers:** ISO/IEC 27001 and ISO/IEC 42001 clauses 6.1.3 and 6.2. Priorities: **P1** a legal duty already "
        "applies or the risk is critical; **P2** needed before the ScoreX go-live; **P3** improvement.",
        "",
    ]
    pr = Counter(t["priority"] for t in d["treatments"])
    out += [table(["Priority", "Actions"], [[p, pr.get(p, 0)] for p in PRIORITIES]), ""]
    plan = sorted(d["treatments"], key=lambda t: (as_date(t["due"]), t["id"]))
    out += [
        "## Actions",
        "",
        table(["ID", "Action", "Risks", "Controls", "Owner", "Due", "Priority", "Status"],
              [[t["id"], t["action"], join(t["risks"]), join(f"`{c}`" for c in t["controls"]), t["owner"],
                as_date(t["due"]).isoformat(), t["priority"], t["status"]] for t in plan]),
        "",
        "## Timeline",
        "",
        "```mermaid",
        "gantt",
        "    title Treatment plan",
        "    dateFormat YYYY-MM-DD",
        "    axisFormat %b %Y",
    ]
    for p in PRIORITIES:
        items = [t for t in plan if t["priority"] == p]
        if not items:
            continue
        out.append(f"    section {p}")
        for t in items:
            tag = "active, " if t["status"] == "In progress" else ""
            out.append(f"    {t['id']} {t['short']} :{tag}{t['id'].lower().replace('-', '')}, "
                       f"{as_date(t['start']).isoformat()}, {as_date(t['due']).isoformat()}")
    out.append("    section Milestones")
    for i, (label, date) in enumerate(MILESTONES, 1):
        out.append(f"    {label} :milestone, m{i}, {date}, 0d")
    out += ["```", "", "## Due by quarter", ""]
    by_q = defaultdict(list)
    for t in plan:
        by_q[quarter(as_date(t["due"]))].append(t)
    for q in sorted(by_q):
        out.append(f"- **{q}:** " + ", ".join(f"{t['id']} {t['short']}" for t in by_q[q]))
    out.append("")
    return "\n".join(out)


OUTPUTS = {
    DOCS / "02-ai-inventory" / "01-ai-system-inventory.md": gen_inventory,
    DOCS / "03-risk" / "02-risk-register.md": gen_risk_register,
    DOCS / "04-controls" / "01-statement-of-applicability.md": gen_soa,
    DOCS / "04-controls" / "02-crosswalk.md": gen_crosswalk,
    DOCS / "04-controls" / "03-risk-treatment-plan.md": gen_treatment_plan,
}


# --------------------------------------------------------------------------- CLI
def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("command", choices=["validate", "build", "check"])
    args = parser.parse_args()

    d = load_all()
    errors = validate(d)
    if errors:
        print(f"✗ {len(errors)} problem(s) found:")
        for e in errors:
            print(f"  - {e}")
        return 1
    applicable = sum(1 for c in d["controls"] if c["applicable"])
    print(f"✓ Registers consistent: {len(d['facts'])} gaps, {len(d['ai-systems'])} AI systems, "
          f"{len(d['risks'])} risks, {applicable} applicable controls, {len(d['treatments'])} actions.")
    if args.command == "validate":
        return 0

    stale = []
    for path, gen in OUTPUTS.items():
        content = gen(d).rstrip() + "\n"
        rel = path.relative_to(ROOT)
        if args.command == "build":
            path.parent.mkdir(parents=True, exist_ok=True)
            path.write_text(content, encoding="utf-8")
            print(f"  wrote {rel}")
        elif not path.exists() or path.read_text(encoding="utf-8") != content:
            stale.append(str(rel))
    if stale:
        print("✗ Generated docs are out of date. Run: python scripts/grc.py build")
        for s in stale:
            print(f"  - {s}")
        return 1
    if args.command == "check":
        print("✓ Generated docs are up to date.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
````

---

### File: `.github/workflows/grc.yml`

````yaml
name: GRC checks

on:
  push:
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - name: Validate registers and check generated docs are up to date
        run: python scripts/grc.py check
````

---

### File: `requirements.txt`

````text
pyyaml>=6.0
````

---

### File: `.gitignore`

````text
__pycache__/
*.pyc
.venv/
````
