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
