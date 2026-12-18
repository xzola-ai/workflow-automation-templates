# Risk and control checklist

Go through this before any automated step touches real customers, records or money. Every "no" needs an answer or a human approval step.

## Access

- [ ] Every system the automation uses is listed, with read and write access shown separately.
- [ ] Access is limited to what this workflow needs, not a whole account.
- [ ] Credentials are stored in a secrets store, not in code, documents or chat.
- [ ] Someone named can revoke access in minutes.

## Autonomy levels

For each action, choose one level. Start lower than you think; raise it later.

| Action | Read only | Prepare a draft only | Prepare, a person approves, then it runs | Act on its own |
|---|---|---|---|---|
| | | | | |
| | | | | |

- [ ] Approval happens **before** the action: the system prepares it, a person approves, and only then is it sent or executed. Nothing runs while it waits.
- [ ] Actions that reach customers, change money or delete records start at "draft" or "approve".
- [ ] Thresholds are written down, for example "quotes above a set amount need approval".

## Exceptions and handoff

- [ ] Out-of-scope cases are recognised and passed to a named person, with the context attached.
- [ ] The person receiving a handoff knows they are the owner.
- [ ] There is a way to pause the automation without breaking the underlying process.

## Data and consent

- [ ] Personal data is processed only where there is a lawful basis, and consent where the law requires it.
- [ ] Suppression and opt-out lists are respected before any outreach.
- [ ] Logs do not store more personal data than needed.

## Testing before launch

- [ ] Tested on realistic cases: a normal case, an incomplete case, an out-of-scope case, and an above-threshold case.
- [ ] Each test has an expected result written down before running it.
- [ ] Someone other than the builder reviewed the results.

## After launch

- [ ] Someone checks the results on a fixed schedule in the first weeks.
- [ ] Errors and handoffs are counted, so you know whether to widen or narrow the scope.
- [ ] A connection failure is detected and reported, not silently skipped.
