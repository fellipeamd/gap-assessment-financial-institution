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
