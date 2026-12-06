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
