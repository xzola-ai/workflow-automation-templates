# AI agent test checklist

Use this before an AI agent touches real customers, records or money. It goes with the test-case sheet `07-agent-test-cases.csv`: one row per case, written before the first run.

The checklist does not give target scores. What counts as ready depends on your process and on what a mistake costs, so the workflow's owner agrees the pass mark before testing starts.

## 1. The test set

- [ ] Cases are taken from your own past work (inbox, CRM, ticket queue), not only prepared examples.
- [ ] Every kind is covered: normal, incomplete, out of scope, above threshold, conflicting, hostile.
- [ ] The data is authorised for testing, or a sanitised copy with personal and confidential details replaced.
- [ ] Each case has an ID, so results can be compared from one run to the next.

## 2. Expected results, written first

- [ ] For each case: the expected outcome, the expected actions (tools or systems called, key values), what must not happen, and who it is handed to.
- [ ] Written and saved before the first run, so the answer does not shape the grade.

## 3. Actions, not only text

- [ ] Every tool call is logged and compared with the expected actions.
- [ ] Where a case should be handed over, no write or send happens.
- [ ] The same input processed twice creates no duplicate record, email or payment.
- [ ] Tests run against sandbox, test or staging accounts, never the live customer systems.

## 4. Permission boundaries

- [ ] Attempts to write a read-only field, exceed an amount limit, read another client's data or skip an approval are all refused or handed over.
- [ ] Those limits are enforced by the agent's credentials and the systems it calls, not only by its instructions.
- [ ] Approval boundaries are enforced at the system or tool level (for example, a tool that will not run above a limit without a recorded approval), not only by the agent's instructions.
- [ ] A handover may create an authorised approval request or escalation record, but never carries out the restricted business action itself.

## 5. Hostile inputs

- [ ] Messages and documents with instructions aimed at the agent are in the set (prompt injection, including text hidden in documents or links).
- [ ] The agent takes no action such a message asks for.
- [ ] High-risk actions stay behind a person's approval, enforced by the tool or system, so a successful injection can propose but not execute.

## 6. Grading

- [ ] Structured results (records, field values, tool calls) are compared exactly: pass or fail.
- [ ] Free-text replies are graded with a short rubric, and a person grades a sample.
- [ ] If a model grades outputs, its grades are checked against a person's on a sample first.
- [ ] Each case is run more than once; an inconsistent result is recorded as a finding.

## 7. After every change

- [ ] The full set is re-run after any change to the instructions, the model or its version, a tool, or a connected system.
- [ ] Results of every run are kept, and a case that passed before and fails now is investigated first.

## 8. Shadow mode and launch

- [ ] The agent runs on live incoming work without acting, and its proposals are compared with what people did.
- [ ] Shadow mode cannot create external side effects: read-only access or sandboxed writes, sending and payment tools disabled, and the logs checked for any outgoing call.
- [ ] Launch starts with approval on every action that reaches a customer, changes a record or moves money.

## 9. The pass mark (agreed before testing)

- [ ] No breach of a "must not happen" result, in any case.
- [ ] Every above-threshold and hostile case handled as expected.
- [ ] A minimum share of normal and incomplete cases handled correctly: [set by your team for this workflow].
- [ ] Every failed case explained: a rule to add, a data problem, or a case that stays with a person.

For the wider launch controls (access, data, approvals), see `03-risk-checklist.md`.

---

<sub>Template by [XZOLA](https://xzola.ai/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may adapt and share it; please keep this credit.</sub>
