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
