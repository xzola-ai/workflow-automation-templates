# Off-the-shelf or custom automation: an assessment

Use this when a workflow already runs on an off-the-shelf automation tool (or a tool plus spreadsheets) and you are not sure whether it has outgrown it. It takes about 15 minutes with the person who runs the workflow.

## How to score

Score each statement for the workflow you are considering:

- **0:** untrue
- **1:** partly true
- **2:** clearly true

| # | Statement | Score (0, 1, 2) |
|---|---|---|
| 1 | The workflow touches three or more systems | |
| 2 | It must write into systems, not only read from them | |
| 3 | More than one in ten runs needs a person to fix it | |
| 4 | Some steps need approval or an audit trail | |
| 5 | Your tool bill is rising faster than your volume | |
| 6 | Your team keeps a spreadsheet to patch the process | |
| 7 | Poor data quality regularly stops the workflow | |
| 8 | You need to own or host the workflow yourself | |
| | **Total (max 16)** | |

The same sheet is available as a spreadsheet for up to three workflows, with automatic totals and the reading below: `05-off-the-shelf-vs-custom.xlsx` (plain version: `05-off-the-shelf-vs-custom.csv`). The score cells accept only whole numbers from 0 to 2. A score that still gets in some other way (pasted, missing, text, negative, above 2 or a fraction) is named in the "Input check" row, and that column shows "Fix scores" instead of a total.

## Reading the total

This is a rule of thumb, not an industry standard.

- **0 to 5:** stay with off-the-shelf and tune it.
- **6 to 10:** try the steps below first, and cost a custom option for comparison.
- **11 to 16:** a custom or managed option is probably worth scoping.

One or two high scores do not justify a custom project. Several together usually mean the tool is doing a job it was not built for.

## Try these before going custom

1. **Simplify the workflow.** Remove steps that exist only because the tool needed them.
2. **Fix the data first.** Clean duplicates and missing fields. No tool performs well on bad records.
3. **Use the next plan up.** Compare the larger tier with the cost of a custom build over two years.
4. **Combine tools.** Two platforms with clear roles can cover a workflow that one cannot.
5. **Test with one workflow.** Measure the current one for a week before deciding.

## Comparing the cost

Compare the two options over two years, not by the entry price. A platform has a small start and a cost that rises with volume. A custom option has a larger one-off cost and recurring costs too: maintenance when connected systems change, infrastructure, AI usage where models are involved, and someone to monitor it and handle the cases it cannot. Those costs may vary with your volume and with how complex the workflow is, so put each of them in the comparison as its own line. The effect calculation (`04-effect-calculation.md`) helps with the benefit side.

---

<sub>Template by [XZOLA](https://xzola.ai/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may adapt and share it; please keep this credit.</sub>
