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
