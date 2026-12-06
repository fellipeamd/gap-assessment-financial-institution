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
