# Ledgerline

A budget analyzer for property owners associations. It forecasts each budget line with its own method, tracks actuals month by month, tests which assumptions move the results most, turns the accounting forecast into year-end cash scenarios, drafts next year's budget, and models reserve funding over 30 years. You can load your own budget from Excel or CSV.

**Live demo:** https://real-kenneth.github.io/ledgerline/

> All data in this repository is fictional. "Pecan Hollow POA" and every figure in the demo are invented. Ledgerline was built from an independent analysis I did for a real association, whose records are kept private.

## Why it exists

I built an Excel budget model for a residential property owners association and found an expense line that had already exceeded its full-year budget by mid-year. The spreadsheet answered one question once. Ledgerline turns that analysis into a reusable tool and handles problems the spreadsheet glossed over:

- Dues collected in January, an insurance premium not yet billed, and a monthly electric bill should not be projected the same way.
- An accounting surplus is not cash: receivables may not be collected, and bad debt is not a payment.
- The records were incomplete (no receivable aging, no reserve component inventory), so those items are treated as visible assumptions rather than facts.

## What it does

The page has five tabs, so the answer comes first and the detail is one click away.

| Tab | What it shows |
| --- | --- |
| Overview | The forecast surplus, year-end cash range, and 2027 budget in four figures; the lines that need attention, ranked by dollar impact; and expenses by month against an even share of the budget. |
| Budget | Every line with its budget, actual, forecast, and status. Select a line to see how it is forecast (run rate, full-year amount recognized, scheduled payment, or estimate), its running total against budget pace, its monthly actuals, and its 2027 amount. Also the preliminary 2027 budget. |
| What-if | Sensitivity analysis: a tornado chart showing which assumptions move year-end cash, the 2027 surplus, or the reserve contribution most, plus sliders to build a combined scenario. Also the step-by-step year-end cash calculation. |
| Reserves | 30-year pooled cash flow on illustrative data: the minimum year-1 contribution that meets year-end balances and a stricter replacement-first low point, plus percent funded. |
| Data & settings | Upload an Excel or CSV budget (read in the browser, never sent anywhere), download a template, line-by-line checks against the source, 24 automated calculation tests, and the methods. |

## Methods and assumptions

- **Share of year elapsed** is computed from the actuals cutoff date, not month-end.
- **Monthly actuals** sum to each line's actual to date. The budget-pace line is an even share of the annual budget, a reference rather than a seasonal budget.
- **Sensitivity analysis** changes one assumption at a time across a stated range while holding the rest at the base case. The ranges are illustrative choices, not probabilities.
- **Status thresholds** (5% watch, 15% over, plus a dollar materiality threshold) are configurable management screens, not industry standards.
- **Assessment discounts** are contra-revenue: they reduce revenue and never receive a favorable flag. Only discounts not yet recorded reduce future cash collections.
- **Cash scenarios** remove only the remaining portion of bad-debt expense from payments and never treat a forecast below the recorded amount as a cash refund.
- **Reserve costs** are inflated from the cost-estimate year; component age comes from a separate valuation year. Interest is earned on the opening balance each year (an approximation, disclosed on the page).
- **Minimum contributions** are threshold-funding results, not full funding. Percent-funded bands (under 30% weak, 30% to under 70% fair, 70% and above strong) follow common practitioner guidelines, not a CAI-mandated grade.
- **Invalid inputs** (a fractional year, a useful life under 1) block the reserve calculation with a visible warning instead of silently dropping a replacement.

## How it was built

I built Ledgerline with Claude, an AI assistant: I set the goals, supplied the data and finance requirements, and Claude wrote the code. I then had a second AI system, ChatGPT, review the methodology and later inspect and run the code, and I directed Claude to fix what each review found. Those reviews caught ten modeling errors, including blanket annualization of front-loaded dues, treating an accounting surplus as cash, and a reserve check that only looked at year-end balances.

## What is and isn't established

- **Checked:** the private version reproduces the source workbook's totals, and the calculations pass the built-in tests.
- **Not established:** board adoption of any recommendation, realized savings, the accuracy of the forecasts, receivable collectibility, or the real association's reserve needs.

## Run it

Open `index.html` in a browser. It is a single self-contained file with no build step; edits are saved in your browser only.
