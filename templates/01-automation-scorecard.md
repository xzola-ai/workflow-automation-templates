# Automation scorecard

Use this to compare three or four candidate workflows before you automate anything. It takes about 20 minutes with the people who do the work.

## How to score

Score each workflow from 0 to 2 on each criterion:

- **0:** no, or we don't know
- **1:** partly
- **2:** clearly yes

| # | Criterion | Question to ask | 0 | 1 | 2 |
|---|---|---|---|---|---|
| 1 | Frequency | How often does this happen? | Quarterly or less | Monthly | Daily or weekly |
| 2 | Rules | Could you explain it to a new hire in one page? | No, it depends on judgement every time | Mostly, with some judgement calls | Yes, the steps are recognisable |
| 3 | Clear outcome | Can you tell when it was done right? | Only after weeks, or not at all | Usually, with some checking | Yes, immediately |
| 4 | Reachable tools | Does the information live in systems that can be connected (API, export, shared inbox)? | Paper, phone calls or personal memory | Some systems, some manual copying | Yes, all of it |
| 5 | Recoverable mistakes | If a step goes wrong, can it be caught and fixed before it causes real damage? | No, it reaches customers or money directly | With a review step | Yes, easily |

## Scoring sheet

| Workflow | Frequency | Rules | Clear outcome | Reachable tools | Recoverable mistakes | Total (max 10) | Team frustration (low/med/high) |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

The same sheet is available as a spreadsheet with automatic totals, ranking and the approval flag: `01-automation-scorecard.xlsx` (plain version: `01-automation-scorecard.csv`). A score that is text, negative, above 2 or a fraction is named in the "Input check" column, and that row shows "Fix scores" instead of a total.

## Reading the result

- **8–10:** a good first candidate. Map it next (`02-process-description.md`).
- **5–7:** possible. Find out which criterion pulls the score down; often it is a missing rule or an unreachable tool that can be fixed first.
- **0–4:** not a first project. Revisit it after a simpler workflow is running.
- **Ties:** prefer the workflow your team is most frustrated with.
- **Hard stop:** a 0 on "recoverable mistakes" means the workflow needs a human approval step **before** any action runs (`03-risk-checklist.md`), whatever the total.

## Typical first candidates

Replying to new enquiries, weekly reporting, chasing missing documents, preparing records for review.

---

<sub>Template by [XZOLA](https://xzola.ai/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may adapt and share it; please keep this credit.</sub>
