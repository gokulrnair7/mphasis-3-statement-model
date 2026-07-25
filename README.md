# Integrated 3-Statement Financial Model & Scenario Planning Engine: Mphasis Ltd.

**A fully linked historical model of Mphasis Ltd (consolidated), FY2024–FY2026 — where the Income Statement, Balance Sheet, and Cash Flow Statement connect and the balance sheet actually balances.**

> Scope, stated honestly: this is a **linked historical model**, not a forecast. It rebuilds three years of reported financials as a connected system. Forward projections (driver-based forecasting) are a planned Stage 2 and are **not** included here.

---

## What this is (and why it exists)

Most people can copy three financial statements into Excel. Far fewer can make them *talk to each other*. That's the whole point of a 3-statement model, and it's what I set out to prove I could do.

I took Mphasis Ltd's actual reported numbers, rebuilt all three statements in Excel, and wired them together so that the same figures flow between statements the way they do in real accounting — profit into reserves, cash into the balance sheet — and the balance sheet still ties out to the rupee. When "Assets = Liabilities + Equity" holds *because of the links, not because I typed it*, the model is doing its job.

I picked Mphasis deliberately: an IT services company with near-zero debt, no inventory, and a single clean business. That keeps the mechanics visible instead of buried under complexity — the right choice for a model whose purpose is to demonstrate the linkages clearly.

---

## The three links that make it a *model*, not three tables

| # | Link | From → To | What it proves |
|---|---|---|---|
| 1 | **Profit → Reserves** | Net Profit (Income Statement) → Reserves roll-forward (Balance Sheet) | Retained earnings accumulate on the balance sheet |
| 2 | **Cash flow → Balance Sheet** | Closing Cash (Cash Flow Statement) → Cash line (Balance Sheet) | The period's cash movement resolves into the cash balance |
| 3 | **Cash carved from Other Assets** | Reported "Other Assets" − Cash (referenced from Assumptions) | Splitting cash into its own line without changing total assets |

Every derived number is a **formula**, not a typed value. The only hardcoded cells are genuine raw inputs (reported figures), entered once in a labelled area and referenced everywhere else. That's the discipline that lets the model flow when an input changes.

---

## How I built it

1. **Income Statement** — entered reported figures; Operating Profit, PBT, and Net Profit are computed, not typed.
2. **Balance Sheet** — built both halves, then added a **Reserves roll-forward** (Opening + Net Profit − Dividends + Other Equity Adjustments = Closing) so reserves are *calculated* from profit, not pasted.
3. **Cash Flow Statement** — rebuilt the Operating/Investing/Financing structure, including the **"Effect of exchange rate changes"** line, so closing cash reconciles exactly to the audited annual report.
4. **Linked cash** — split cash out of "Other Assets," then linked the balance sheet's cash line to the cash flow's closing cash.
5. **Validated** — the balance check reads **0.00 across all three years**, with cash flowing live from the cash flow statement into the balance sheet.

---
## Model Screenshots

**Income Statement**
![Income Statement](income-statement_forecast.png)

**Balance Sheet — note the Balance Check = 0.00 across all three years**
![Balance Sheet](balance-sheet_forecast.png)

**Cash Flow Statement — closing cash links to the balance sheet**
![Cash Flow Statement](cashflow-statement_forecast.png)

---

## Reconciliation anchors (the proof it works)

| Check | FY24 | FY25 | FY26 |
|---|---|---|---|
| Net Profit (₹ Cr) | 1,554.82 | 1,702.13 | 1,862.61 |
| Total Assets = Total Liab. & Equity (₹ Cr) | 14,000.33 | 14,744.33 | 17,781.92 |
| Closing Cash (₹ Cr) | 804.91 | 986.34 | 1,122.92 |
| **Balance Check** | **0.00** | **0.00** | **0.00** |

Closing cash ties to the FY26 Annual Report's audited Consolidated Cash Flow Statement.

---

## Data sources

- **Income Statement & Balance Sheet:** screener.in (consolidated, summarised).
- **Cash Flow Statement & closing cash balances:** Mphasis FY2026 Annual Report — Consolidated Statement of Cash Flows.
- **Units:** all figures standardised to **₹ Crores** (annual-report figures were in ₹ million and converted ÷10).

---

## Honest limitations (read this — it's the point)

A model is only trustworthy if you're upfront about where it's approximate. Mine has three known simplifications, and I'd rather flag them than have them found:

1. **The reserves "plug."** Reserves moved by more than retained earnings each year, so the roll-forward carries an *Other Equity Adjustments* line (~₹214–435 Cr/yr). This captures items that bypass the P&L and hit equity directly — mainly **OCI (foreign-currency translation** on Mphasis's overseas subsidiaries) and **share-based-payment (ESOP) reserves**.
2. **Dividends are estimated,** not actual. I derived them from the payout ratio (payout % × net profit) rather than actual dividends paid, so a small dividend-estimate residual also sits inside the plug above. Replacing this with reported dividends paid would shrink and clean the plug — a planned refinement.
3. **Historical only.** This is three years of *linked historicals*. It does not project forward. Driver-based forecasting is Stage 2.

---

## What this demonstrates

- Linked 3-statement modelling (the interlock between IS, BS, and CF)
- Reserves roll-forward and cash-flow reconciliation, including the FX-effect line
- Reference-driven model design — no hardcoded derived values
- Reconciling data across two sources and standardising units
- The judgment to state assumptions and limitations plainly

---

## What's next (Stage 2 - Forecasting & Dynamic Modeling)

The next phase of this project involves transitioning the historical baseline into a fully dynamic, forward-looking evaluation tool.
    >Driver-Based Forecasting: Developing a 3-to-5-year forward projection driven by core operational variables, including granular revenue growth vectors, EBITDA margin expansion assumptions, Capex schedules, and working capital efficiency ratios.
    >3-Statement Integration: Linking the forecasted Income Statement and Cash Flow metrics dynamically back into the Balance Sheet.

---

*Built as a portfolio project to demonstrate financial-modelling fundamentals. Figures are from public filings; any approximations are flagged above.*
