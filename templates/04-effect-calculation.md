# Effect calculation

A simple model of what automating one workflow is worth, and what it actually saves. It is a planning aid, not a forecast. Replace every input with your own numbers.

A spreadsheet version with the same formulas is in `04-roi-calculator.xlsx`.

The spreadsheet checks every input: it must be a number, 0 or more, cases a whole number, minutes per case at most 480, review and monitoring hours at most 744 a month (the hours in a month). An input outside these limits is named next to it, and every result reads "Check inputs" instead of a wrong number. Where a formula would divide by zero (an hour worth 0, no costs, no positive monthly net) the cell says so in words.

## Two views: keep them apart

- **Capacity view:** counts every cost, including your own people's time (setup hours, monitoring hours), and values released time at the hourly value of the people involved. It answers "is this a good use of our time and money?". Released time is real capacity, but it is not money saved.
- **Cash view:** counts only money that is actually paid or actually stops being paid. Internal time is left out on both sides. It answers "what happens to our bank balance?". Examples of cash savings: fewer paid overtime or contractor hours, a cancelled tool, a contract not renewed.

Report both side by side. Never add them together.

## Inputs

| Input | Symbol | Counts in | Your value |
|---|---|---|---|
| Cases per month | N | capacity | |
| Minutes saved per case | m | capacity | |
| Review and exception hours per month that people still spend | R | capacity | |
| Value of one hour of the people involved | V | capacity | |
| Running cost per month, paid in money | C | both | |
| Monitoring and maintenance per month, internal hours | Mh | capacity | |
| One-time setup, paid in money | S | both | |
| One-time setup, internal hours | Sh | capacity | |
| Spending that actually stops per month (paid hours, tools, contracts) | D | cash | |

## Formulas

**Capacity view**

- Gross hours saved per month: G = N × m / 60
- Hours released per month: H = G − R
- Value of released time per month: H × V
- Recurring cost per month: C + Mh × V
- One-time cost: S + Sh × V
- Monthly net: H × V − (C + Mh × V)
- 12-month ROI: (12 × H × V − one-time cost − 12 × recurring cost) ÷ (one-time cost + 12 × recurring cost)
- Payback in months: one-time cost ÷ monthly net, only if the monthly net is positive
- Review and exception hours at which the monthly net is zero: R₀ = G − (C + Mh × V) / V

**Cash view**

- Monthly net: D − C
- 12-month ROI: (12 × D − S − 12 × C) ÷ (S + 12 × C)
- Payback in months: S ÷ (D − C), only if D − C is positive

## Illustrative example

These are invented teaching numbers, not benchmarks. The automation has no setup cost and needs no internal monitoring time.

- **Inputs:** N = 100 cases, m = 6 minutes, R = 4 hours, V = $25 per hour, C = $180 per month, Mh = 0, S = $0, Sh = 0, D = $0 (no spending stops).
- **G** = 100 × 6 / 60 = **10 hours**; **H** = 10 − 4 = **6 hours**
- **Capacity:** value 6 × $25 = $150 a month; monthly net $150 − $180 = **−$30**. 12-month ROI: ($1,800 − $2,160) ÷ $2,160 = **−16.7%**. Payback: no setup cost.
- **Cash:** monthly net $0 − $180 = **−$180**. 12-month ROI: −$2,160 ÷ $2,160 = **−100%**. The automation is a new cost; its value depends on what the team does with 6 released hours.
- **If review drops to 2 hours:** H = 8, value $200, **capacity net = +$20 a month**. The cash net stays at −$180.
- **Break-even review time:** R₀ = 10 − $180 / $25 = **2.8 hours**

## Sensitivity check

Recalculate the capacity monthly net with each input moved by 20% in the unfavourable direction, one at a time, keeping the others as they are. Then look at the worst of the five.

| Change | Example as given (review 4 h) | Example with review 2 h | Yours |
|---|---|---|---|
| Fewer cases (N × 0.8) | −$80 | −$30 | |
| Less time saved per case (m × 0.8) | −$80 | −$30 | |
| More review time (R × 1.2) | −$50 | +$10 | |
| Higher running cost (C × 1.2) | −$66 | −$16 | |
| Lower value of an hour (V × 0.8) | −$60 | −$20 | |
| **Capacity net before any change** | **−$30** | **+$20** | |
| **Verdict** | Already not positive | Fragile | |

**How to read the verdict** (the spreadsheet shows the same three readings):

- **Already not positive:** the capacity net is $0 or less with your inputs as they are. The 20% test adds nothing; improve the base case first, for example by cutting review time.
- **Fragile:** the capacity net is positive now, but at least one 20% change makes it negative. Treat the case as uncertain: narrow the scope or reduce review time before committing.
- **Robust:** the capacity net stays at $0 or more under every single 20% change.

The check covers the capacity view only. Judge the cash view on its own.

## What this model leaves out

- **Quality effects:** faster replies, fewer errors. Track them separately; don't add them in as money without evidence.
- **The baseline:** measure the "before" numbers over one full cycle of the process (for finance, a whole month including month-end), not a quiet week.

---

<sub>Template by [XZOLA](https://xzola.ai/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may adapt and share it; please keep this credit.</sub>
