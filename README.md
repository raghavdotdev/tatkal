# Tatkal

**Get Indian MSMEs paid on invoice day — without needing their large buyer's permission.**

> An open-source concept for a problem from Razorpay's "Fix My Itch": *"Why can't SMEs get paid without their large buyer's permission?"* (Itch Score 82.8). The thinking and the artifacts are done and free to use. The building, the validation, and the real-world proof are open — pick up whatever you want and run with it.

---

## The problem

Small suppliers in India ship goods, raise an invoice, then wait 60–90 days while a large buyer sits on the cash — financing the buyer's inventory on their own backs, often borrowing at informal rates just to make payroll. India's MSME credit gap is **₹20–25 lakh crore**.

## Why it isn't already solved

Every existing fix — **TReDS** (RXIL, M1xchange, Invoicemart, KredX) and **anchor-led supply-chain finance** (Vayana, Credlix, CashFlo) — is gated on the **large buyer cooperating**: registering on a portal and approving each invoice. Big buyers refuse (it exposes their supplier list to competitors and forces auto-debit). Result: **~70,000 MSMEs served out of ~63 million** — ~0.1% reach after years of mandates.

## The idea

**Take the buyer off the critical path.** Don't ask them to approve anything. Underwrite the invoice from data you can already trust — the GST-verified e-invoice (IRN) trail and how that buyer has *actually* paid before — and advance the cash anyway. It's the one thing incumbents structurally can't do, because their entire model depends on the buyer showing up.

## The honest risk

This is a lending business. The economics work until losses hit **~1.43% of financed volume** (see the model). Whether data-led underwriting can hold losses under that — on exactly the riskier, non-acknowledged invoices TReDS won't touch — is **unproven**, and only a small real-money pilot can prove it. We don't hide this; it's the whole bet.

---

## What's in this repo

| File | What it is |
|------|-----------|
| `tatkal-prototype.html` | Interactive product demo — live underwriting, fraud/duplicate declines, risk-priced offers. Open in any browser. |
| `tatkal-unit-economics.html` | Interactive unit-economics & risk model. Stress every assumption; watch the break-even move. |
| `Tatkal-pitch-deck.pptx` | The full narrative, with the de-risking pilot as its spine. |
| `Tatkal-operating-plan.md` | How to run the project; 30-day validation roadmap. |
| `Tatkal-discovery-script.md` | A non-leading customer-discovery script + conversation log. |
| `Tatkal-solution-scorecard.md` | Honest audit + the assumption tracker (A1–A8) that must be validated. |
| `Tatkal-founder-handoff.md` | A one-page brief to recruit a builder. |
| `CONTRIBUTING.md` | Where help is most needed. |

## Project status

**Concept stage.** Designed and internally stress-tested; **zero real-world validation.** See `Tatkal-solution-scorecard.md` for exactly what's proven (little) and what isn't (most of it). The most valuable contribution right now is **evidence**, not code.

## How to help (short version)

The highest-leverage open problems, in order:

1. **Talk to suppliers.** Validate (or kill) the pain and the wedge. Log it against assumptions A1/A2.
2. **Pressure-test the risk.** If you've run a lending/NBFC book, tell us where the 1.43% break-even logic breaks (A3, A7).
3. **Map the data + regulatory path.** GST IRN access, bank-statement data, and the NBFC/factoring/co-lending route (A4, A8).
4. **Harden the underwriting model.** Turn the toy scorer into something real (A3).

See `CONTRIBUTING.md` for detail.

## License

MIT — see `LICENSE`. Use it, fork it, build a company on it. No strings. That's the point.

## Credits

- **Steward & owner of record:** Raghav ([@raghavdotdev](https://github.com/raghavdotdev)) — made the decisions, holds the keys, and is accountable for the project.
- **Built with:** Claude (Anthropic) — an AI collaborator that did much of the research, prototyping, modelling, and writing, working turn-by-turn alongside the steward.
- **Problem sourced from:** Razorpay's "Fix My Itch" (Itch Score 82.8).

---

*Built as a concept with an AI collaborator doing the heavy lifting; stewarded by a human of record. If you take this somewhere real, that's the whole idea. Start where India itches.*
