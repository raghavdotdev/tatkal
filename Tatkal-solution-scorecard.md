# Tatkal — Solution Scorecard & Honest Audit

*A living document. Updated each week as we learn. The point is to never confuse "we built materials" with "we solved the problem."*

---

## The honest verdict: are we solving it?

**No — not yet.** We've designed a solution that is coherent, defensible, and differentiated. We have **not** solved the problem, because the problem is only solved when a real supplier gets paid on invoice day.

| Stage | Status |
|---|---|
| Problem understood | ✅ Done |
| Solution designed | ✅ Done |
| Solution validated with real customers | ⬜ Not started |
| Risk (loss rate) proven with real money | ⬜ Not started |
| Live product paying real suppliers | ⬜ Not started |

**Distance to "solved":** a live product, a funding line, and a cohort of real invoices repaying under the ~1.4% loss line. Everything we have is upstream of that.

---

## Per-artifact audit

### 1. Product prototype (`tatkal-prototype.html`)
- **Strength:** Makes the wedge tangible — live underwriting, fraud + duplicate declines, risk-priced offers. Shows the *hard* parts, not just a pretty dashboard.
- **Weakness:** The underwriting logic is hand-tuned demo math. No real GST/bank integration. "Buyer behaviour score" is a formula, not a trained model.
- **Status:** Strong as a concept demo. Useless as production credit logic.

### 2. Unit-economics model (`tatkal-unit-economics.html`)
- **Strength:** Forces the business to confront its own numbers. Surfaces the real insight — thin margin, the 1.43% break-even line. Math independently verified.
- **Weakness:** Every input is an assumption. Loss rate, cost of funds, and opex are *guesses* grounded in benchmarks, not Tatkal's actual experience.
- **Status:** Trustworthy as a sensitivity tool. Not a forecast.

### 3. Pitch deck (`Tatkal-pitch-deck.pptx`)
- **Strength:** Synthesizes the whole story; leads with the honest risk; pilot as the spine.
- **Weakness:** It's a story, not traction. Persuasive ≠ proven.
- **Status:** Ready to show. Will get "come back with pilot data."

### 4. Operating plan (`Tatkal-operating-plan.md`)
- **Strength:** Right priorities — discovery before building. Clear roles.
- **Weakness:** Untested in contact with reality; no conversations logged yet.
- **Status:** A plan, not progress.

### 5. Discovery script (`Tatkal-discovery-script.md`)
- **Strength:** Honest, non-leading, designed to find disconfirming evidence.
- **Weakness:** Only as good as the conversations it's used in — currently zero.
- **Status:** Ready to use tomorrow.

### 6. Founder handoff brief (`Tatkal-founder-handoff.md`)
- **Strength:** Makes the problem attractive to a real builder; honest about risk.
- **Weakness:** Adoption depends entirely on human delivery and a fitting recipient.
- **Status:** Ready to deliver.

---

## The solution overall

**Strengths**
- A wedge incumbents structurally *can't* copy (their model needs the buyer).
- A moat that compounds with data no competitor can collect.
- Economics that are honest about being thin, with a clear de-risking path.
- The riskiest unknown is named and quantified, not hidden.

**Weaknesses & open holes**
- **Zero real-world validation.** No supplier, no operator, no rupee.
- **The core risk is unproven** — losses under 1.4% is a hope, not a result.
- **Data access is assumed.** We have not confirmed we can pull GST IRN feeds + bank-settlement data at the quality/speed the product needs.
- **No capital or licensing path.** This is an NBFC lending book — funding line, RBI factoring/assignment rules, and co-lending structure are entirely unaddressed.
- **Underwriting is a toy.** No default-correlation, concentration limits, or fraud typologies beyond duplicates (circular trade, related-party invoices are unmodeled).
- **The "negotiation" angle is thin** — more feature than defensible mechanism.

---

## Assumption tracker — the things that must be true

*This is the heart of the scorecard. We update "Evidence" and "Status" as we learn.*

| # | Assumption | Why it's load-bearing | Evidence so far | Status |
|---|---|---|---|---|
| A1 | The cash-flow pain is real and urgent | No pain, no product | Research only | ⬜ Unvalidated |
| A2 | Buyers won't cooperate with TReDS/SCF (the wedge) | The entire reason to exist | Industry sources say so; no customers confirm | 🟡 Supported, not validated |
| A3 | Realized losses can stay under ~1.43% of volume | The business dies above it | None | ⬜ Unproven (needs pilot) |
| A4 | We can access GST IRN + bank data reliably | The underwriting depends on it | Assumed | ⬜ Unverified |
| A5 | Cost of funds ~10% is achievable | Existential to margin | Benchmark only | ⬜ Needs a lender |
| A6 | Suppliers will pay the fee (~3–4%) | Revenue | None | ⬜ Unvalidated |
| A7 | Fraud is controllable beyond duplicates | A single ring can sink the book | Designed, untested | 🟡 Partial |
| A8 | A workable regulatory/licensing path exists | Can't lend without it | Not examined | ⬜ Open |

**Legend:** ✅ validated · 🟡 partial/indirect · ⬜ unvalidated

---

## What I'll track going forward (tie to the weekly sync)

- Discovery conversations completed (target 15–20)
- % where the pain surfaced **unprompted**
- % that confirm the "buyer won't cooperate" wedge **unprompted** (validates A2)
- Operator verdicts on the loss/break-even story (stress A3)
- Any real numbers learned → fold into the unit-economics model
- Assumptions that moved status this week — and any that got **disproven** (most valuable)

*Honest scorekeeping is how we avoid falling in love with a solution that doesn't work. Bring me evidence and I'll move these rows — in either direction. — your engine*
