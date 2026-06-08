# Contributing to Tatkal

Thanks for looking. Tatkal is a concept-stage open-source project, so "contributing" here is less about pull requests and more about **turning hypotheses into evidence.** The honest scorecard (`Tatkal-solution-scorecard.md`) tracks eight assumptions that must be true for this to work — almost all of them are currently unvalidated. Moving any one of them, in either direction, is a real contribution.

## Where help matters most

### 1. Customer evidence (highest priority)
You don't need to code. If you can talk to MSME owners who sell to slow-paying buyers:
- Use `Tatkal-discovery-script.md` (it's non-leading on purpose).
- Log conversations with the template in that file.
- Open an issue / send notes tagged **A1** (is the pain real?) and **A2** (do buyers really refuse to cooperate?).

### 2. Risk & credit expertise
If you've run a lending or NBFC book, or worked in invoice finance:
- Tell us where the **1.43% break-even** logic is naive.
- Help define real fraud typologies beyond duplicate-financing (circular trade, related-party invoices, GST gaming). Tag **A3 / A7**.

### 3. Data & regulatory mapping
- How to access **GST e-invoice (IRN)** data and **bank-statement** feeds at production quality (**A4**).
- The viable **regulatory path**: NBFC licensing, factoring/assignment rules, co-lending structures (**A8**).

### 4. The underwriting engine
- The current buyer-behaviour score in `tatkal-prototype.html` is hand-tuned demo math. Replace it with something real: default-correlation analysis, concentration limits, a trained model (**A3**).

### 5. Funding & unit economics
- Real benchmarks for cost of funds and opex for a lending book of this kind (**A5**).
- Evidence on supplier willingness-to-pay the fee (**A6**).

## Ground rules

- **Be honest about evidence.** A disconfirming finding is more valuable than a flattering one. If the data kills an assumption, say so loudly.
- **No misrepresentation.** Tatkal is a concept, not a live financial product. Don't describe it as operational, regulated, or funded, and don't solicit money or invoices from real suppliers under its name.
- **Real humans front anything outward-facing.** Customer and partner outreach is done by a named person, in their own voice.

## How to propose a change

Open an issue describing what you learned or want to change, and which assumption (A1–A8) it touches. For docs/code, a normal pull request is fine. Keep the `Tatkal-solution-scorecard.md` tracker updated when an assumption's status moves.

*The goal isn't to defend the idea — it's to find out whether it's true.*
