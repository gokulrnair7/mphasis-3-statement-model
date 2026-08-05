# Integrated 3-Statement Financial Model & Scenario Planning Engine: Mphasis Ltd.

Three years of Mphasis Ltd's reported financials (FY24-FY26) rebuilt as a linked system, then extended into an FY27-FY29 driver-based forecast with a Bear/Base/Bull toggle and a one-page executive summary.

All figures in ₹ Crores. Everything below shows the Base case unless stated otherwise.

---

## What this is

The point of a 3-statement model is that the statements feed each other instead of sitting side by side. This one does that for Mphasis Ltd's reported figures, then builds a forecast on top of the result.

I picked Mphasis because it keeps the mechanics visible: an IT services company carrying almost no debt, no inventory, and one business line.

The project has three stages, and the first two are validated differently.

| Stage | Period | What it does | Strength of validation |
|---|---|---|---|
| 1. Historical linkage | FY24-FY26 | Reported figures rebuilt as a connected system | Genuine. Closing cash comes independently from the cash flow statement and ties to the audited annual report. |
| 2. Forecast engine | FY27-FY29 | Eight drivers, scenario toggle, full 3-statement projection | Structural. Cash is the balancing plug, so the balance check cannot fail. See limitations. |
| 3. Executive summary | FY24-FY29 | KPIs and charts pulled by formula from the statements | Reporting layer. Every figure references the model rather than repeating it. |

---

## The links that make it a model

| # | Link | From, to |
|---|---|---|
| 1 | Profit into reserves | Net Profit (IS) to the reserves roll-forward (BS) |
| 2 | Cash flow into the balance sheet | Closing Cash (CF) to the Cash line (BS) |
| 3 | Cash carved out of Other Assets | Reported "Other Assets" less Cash, referenced from Assumptions |
| 4 | Scenario into the whole model | One cell, through `CHOOSE`/`MATCH`, into revenue growth and operating margin, and from there into all three statements |

Every derived number is a formula. The only hardcoded cells are raw inputs: reported figures and driver assumptions, entered once and referenced everywhere else.

---

## The forecast engine

Eight drivers sit on the `Forecast Assumptions` sheet. Two of them are controlled by the scenario switch, and the rest stay constant across cases.

| Driver | Base | Scenario-controlled |
|---|---|---|
| Revenue growth % | 10.0% | Yes |
| Operating margin % | 18.75% | Yes |
| Tax rate % | 25.8% | No |
| Dividend payout % | 63% | No |
| Other income (% of revenue) | 1.8% | No |
| Depreciation (% of revenue) | 3.5% | No |
| Interest (₹ Cr, flat) | 204 | No |
| Capex (% of revenue) | 4.0% | No |

Change one cell and all three statements re-run.

FY29 output by scenario:

| Case | Growth | Revenue | Operating profit | Net profit | Cash |
|---|---|---|---|---|---|
| Bear | 5.0% | 18,383 | 3,125 | 1,936 | 3,569 |
| Base | 10.0% | 21,136 | 3,963 | 2,523 | 3,342 |
| Bull | 14.0% | 23,526 | 4,705 | 3,043 | 3,134 |

The cash column runs backwards, and that is correct. Other Assets stood at ₹ 8,454 Cr in FY26, roughly double Other Liabilities at ₹ 4,419 Cr. When both scale with revenue, growth ties up more working capital than it releases. Mphasis consumes cash as it grows, and because cash is the forecast plug, the drain surfaces there.

---

## Executive summary

The `Executive Summary` sheet is the reporting layer. It carries a six-year performance table, four KPIs, and two charts, all referencing the statements rather than restating them. FY27-FY29 columns are suffixed F and shaded so no reader has to work out which years are projected.

| Particulars | FY24A | FY25A | FY26A | FY27F | FY28F | FY29F |
|---|---|---|---|---|---|---|
| Revenue | 13,278.52 | 14,229.99 | 15,879.65 | 17,467.62 | 19,214.38 | 21,135.81 |
| Revenue YoY growth % | | 7.2% | 11.6% | 10.0% | 10.0% | 10.0% |
| Operating profit | 2,421.89 | 2,646.98 | 2,978.19 | 3,275.18 | 3,602.70 | 3,962.97 |
| Operating margin % | 18.24% | 18.60% | 18.75% | 18.75% | 18.75% | 18.75% |
| Net income | 1,554.82 | 1,702.13 | 1,862.61 | 2,058.48 | 2,279.46 | 2,522.54 |
| Net income margin % | 11.71% | 11.96% | 11.73% | 11.78% | 11.86% | 11.93% |

Four KPIs, each with the reading that goes with it:

| Metric | Value | What it says |
|---|---|---|
| Revenue CAGR FY24-26 (A) | 9.4% | Growth was uneven. FY25 came in at 7.2%, FY26 at 11.6% |
| Revenue CAGR FY26-29 (F) | 10.0% | Slightly above what the company actually did. A round assumption, not a bottom-up build |
| FY27 free cash flow | 1,567.55 | Covers 78% of the ₹ 1,296.84 Cr dividend. The payout is funded by cash the business makes |
| Cash growth FY26 to FY29 | 197.6% | Cash nearly triples in the Base case, though the Bear case ends with more of it. See the note on working capital above |

Two charts sit alongside. A revenue column chart running FY24 to FY29, with the forecast bars in a lighter shade and the CAGR assumption written on the plot area rather than left for the reader to infer. And an FY27 cash flow bridge, opening cash through operating, investing and financing, closing at ₹ 1,828.73 Cr, with a reconciliation check that reads zero.

---

## Model screenshots

Income Statement, with FY24-FY26 actuals and the FY27-FY29 forecast:

![Income Statement](income-statement_forecast.png)

Balance Sheet, with the balance check at 0.00 across all six years:

![Balance Sheet](balance-sheet_forecast.png)

Cash Flow, showing the historical reconciliation alongside the forecast indirect-method build:

![Cash Flow Statement](cashflow-statement_forecast.png)

Forecast Assumptions, with the eight drivers and the scenario switch:

![Forecast Assumptions](forecast-assumptions.png)

---

## Reconciliation

|  | FY24 | FY25 | FY26 | FY27 | FY28 | FY29 |
|---|---|---|---|---|---|---|
| Revenue | 13,278.52 | 14,229.99 | 15,879.65 | 17,467.62 | 19,214.38 | 21,135.81 |
| Net Profit | 1,554.82 | 1,702.13 | 1,862.61 | 2,058.48 | 2,279.46 | 2,522.54 |
| Closing Cash | 804.91 | 986.34 | 1,122.92 | 1,828.73 | 2,567.21 | 3,341.63 |
| Total Assets | 14,000.33 | 14,744.33 | 17,781.92 | 19,420.51 | 21,185.05 | 23,088.13 |
| Balance Check | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |

Closing cash for FY24 to FY26 ties to the audited Consolidated Statement of Cash Flows in the FY2026 Annual Report. For FY27 to FY29, balance sheet cash equals forecast cash flow closing cash to the paisa.

---

## Data sources

Income statement and balance sheet figures come from screener.in, consolidated and summarised. The cash flow statement and closing cash balances come from the Mphasis FY2026 Annual Report. Everything is standardised to ₹ Crores; the annual report presents figures in ₹ million, so those were divided by 10. The forecast drivers are my own assumptions, informed by the FY24-FY26 ratios, and are not company guidance.

---

## Honest limitations

A model is only worth trusting if you say where it is approximate. Seven things I would rather flag myself than have someone else find.

1. Cash is the forecast plug, so the FY27-FY29 balance check proves nothing. It is derived as Total Liabilities and Equity minus every other asset, which forces the check to zero arithmetically. The FY24-FY26 check is a real test, because cash there comes independently from the cash flow statement. The same caveat covers the forecast cash tie between the two statements: both sides trace back to the same figure, so agreement is an identity rather than a validation.

2. Reserves moved by more than retained earnings in each historical year, so the roll-forward carries an Other Equity Adjustments line of roughly ₹ 214 to ₹ 435 Cr a year. Most of that is OCI on foreign currency translation, plus share-based payment reserves. I hold it flat at ₹ 435.10 Cr through the forecast, which is a placeholder and not a projection.

3. Dividends are estimated from the payout ratio rather than taken from actual dividends paid, so a small residual sits inside that plug.

4. Only two of the eight drivers respond to the scenario switch. Tax, payout, other income, depreciation, capex and interest are identical in Bear, Base and Bull. A real downside case would also compress margins through fixed-cost deleverage.

5. There is no debt schedule. Interest stays flat at ₹ 204 Cr whatever happens to borrowings or cash, and borrowings, investments and CWIP are held constant through the forecast.

6. One growth rate covers all three forecast years, so there is no ramp, and there is no working capital days schedule. Other Assets and Other Liabilities simply scale with revenue.

7. Operating margin is held at the FY26 actual of 18.75% across the whole forecast. That is a deliberate choice rather than a view: I would rather hold the last observed margin than assume an expansion I cannot support. It does mean the model shows no operating leverage as revenue grows.

---

I built this as a portfolio project to demonstrate financial modelling fundamentals. The figures come from public filings, and every assumption and approximation is flagged above.