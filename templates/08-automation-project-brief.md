# Automation project brief

Use this to brief a development team, your own or an outside provider, before an automation is built. It describes the business problem, the work as it is done today and what "done" means; the technical design stays with the people who build it. Keep it short enough to read in one sitting and specific enough to test against.

**Workflow:** [name]  
**Business owner:** [name, role]  
**Technical owner:** [name, role]  
**Date:** [date]

## 1. Goal and baseline

- The problem: [what goes wrong or takes too long today]
- The result we want: [a change in something we can count]
- Target outcome: [what changes, by how much, by when, e.g. first reply within N minutes for N% of enquiries]
- Today's numbers (baseline): [volume per month, time per case, errors, response time, measured on: date]
- Timing: [launch date or deadline, and why it matters]
- Budget: [range for the build, and the monthly running cost we can accept]

## 2. The process today

Describe how the work really runs, including workarounds. `02-process-description.md` can be attached instead.

| Step | Who does it | In which system | Notes |
|---|---|---|---|
| [step] | [role] | [system] | |

## 3. Scope

- In scope: [what the automation does]
- Out of scope: [what it does not do, stated explicitly]

## 4. Systems and access

| System | Read | Create | Change | Delete | Which records | Test account or sandbox? | Who grants access |
|---|---|---|---|---|---|---|---|
| [system] | yes / no | yes / no | yes / no | yes / no | [e.g. deals in pipeline X] | [yes / to be set up] | [name] |

Credentials are shared through a secure channel agreed with [name], never in this document or in chat.

## 5. Data

- Where the data lives: [systems, files]
- Known quality problems: [duplicates, missing fields, inconsistent formats]
- Personal or confidential data involved: [what, and the rules that apply]
- Test data: [which past cases may be used, or a sanitised copy with personal and confidential details removed]

## 6. Rules and approvals

- Business rules, with the numbers: [limits, thresholds, deadlines]
- A person approves before: [anything sent to a customer / any commitment / changes to money or records above X]
- Each approval is enforced in the system or tool (the action cannot run without a recorded approval), not only in the automation's instructions.
- `03-risk-checklist.md` helps decide these points.

## 7. Exceptions and handover

| Kind of case it should not handle | How it is recognised | Who takes it over | What is attached |
|---|---|---|---|
| [e.g. a complaint] | [e.g. keywords, customer flag] | [role] | [the full conversation and record] |

## 8. Acceptance and owners

- Acceptance tests: [number] real past cases, with the expected result written for each before the build starts. If the automation includes an AI agent, `07-agent-test-checklist.md` and `07-agent-test-cases.csv` set out how to build and run them.
- Pass mark (agreed with the business owner before testing): [what must never happen; the share of normal cases that must be handled correctly].
- After launch: [who monitors it, how problems are reported, who decides on changes].

## Before you send it

- [ ] The goal has a measurable target and today's baseline.
- [ ] The timing and the budget range are written down.
- [ ] The process is described as it runs, not as it should.
- [ ] What is out of scope is listed.
- [ ] Every system says read or write, and which records.
- [ ] Every exception has an owner.
- [ ] There are test cases with expected results.

---

<sub>Template by [XZOLA](https://xzola.ai/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may adapt and share it; please keep this credit.</sub>
