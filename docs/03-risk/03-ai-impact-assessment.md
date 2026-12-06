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
