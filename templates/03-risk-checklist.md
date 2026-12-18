# Risk and control checklist

Go through this before any automated step touches real customers, records or money. The checklist has two kinds of items, and they are handled differently:

- **Part A, required before launch:** every box must be ticked. A human approval step does not replace any of them. If one is "no", fix it before launch.
- **Part B, risks you can run through human approval:** a "no" here does not block launch, as long as a person approves each affected action before it runs.

## Part A. Required before launch

### Access

- [ ] Every system the automation uses is listed, with read and write access shown separately.
- [ ] Access is limited to what this workflow needs, not a whole account.
- [ ] Credentials are stored in a secrets store, not in code, documents or chat.
- [ ] Someone named can revoke access in minutes.

### Data and consent

- [ ] Personal data is processed only where there is a lawful basis, and consent where the law requires it.
- [ ] Suppression and opt-out lists are respected before any outreach.
- [ ] Logs do not store more personal data than needed.

### Exceptions, pause and failures

- [ ] Out-of-scope cases are recognised and passed to a named person, with the context attached.
- [ ] The person receiving a handoff knows they are the owner.
- [ ] There is a way to pause the automation without breaking the underlying process.
- [ ] A connection failure is detected and reported, not silently skipped.

### Testing

- [ ] Tested on realistic cases: a normal case, an incomplete case, an out-of-scope case, and an above-threshold case.
- [ ] Each test has an expected result written down before running it.
- [ ] Someone other than the builder reviewed the results.

## Part B. Risks you can run through human approval

These are about what the automation is allowed to do on its own. Where you are not yet sure an action is safe, keep it at "prepare, a person approves, then it runs" instead of delaying the launch.

For each action, choose one level. Start lower than you think; raise it later.

| Action | Read only | Prepare a draft only | Prepare, a person approves, then it runs | Act on its own |
|---|---|---|---|---|
| | | | | |
| | | | | |

- [ ] Approval happens **before** the action: the system prepares it, a person approves, and only then is it sent or executed. Nothing runs while it waits.
- [ ] Actions that reach customers, change money or delete records start at "draft" or "approve".
- [ ] Thresholds are written down, for example "quotes above a set amount need approval".

## After launch

- [ ] Someone checks the results on a fixed schedule in the first weeks.
- [ ] Errors and handoffs are counted, so you know whether to widen or narrow the scope.

---

<sub>Template by [XZOLA](https://xzola.ai/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may adapt and share it; please keep this credit.</sub>
