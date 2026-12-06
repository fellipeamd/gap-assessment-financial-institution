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
