---
name: fail-open-gate-audit
description: Audits code and automations for checks that quietly pass when they error, time out, or have no data, then rewrites them to fail closed and say so loudly. Use when reviewing validation, auth, budget caps, approval checks, dedupe, feature flags, or any automation that reports success too easily. Triggers on "fail open", "fail closed", "it said success but nothing happened", "audit the guards", "silent pass", "why did this get through".
---

# Fail-open gate audit

A gate is any check that decides whether something is allowed to continue: a validation, a permission check, a spend cap, an approval flag, a duplicate check. A gate "fails open" when a problem inside the check (an error, a timeout, missing data) is treated as a pass. The work continues, the report says success, and nobody finds out until the damage shows up somewhere else. This skill finds those gates and makes them fail closed: when the check cannot give a clear yes, the gate stays shut, the result is recorded as unknown (never as a no), and someone is told.

## When to use

- An automation reported success but the result was wrong or missing.
- You are reviewing code that guards money, sends, publishing, or customer-facing claims.
- A gate was added quickly and never tested with bad input.
- A rate or score looks too good to be true.

## Procedure

1. **List the gates.** Search for every place a decision is made about continuing: validators, auth and identity checks, caps and limits, approval and "enabled" flags, dedupe lookups, filters, status checks, and any `if` before a write, a send, or a paid call.
2. **For each gate, ask the six questions.** Answer all six for every gate. If a question does not apply, write n/a. Do not skip it. What happens when:
   - the check throws an error?
   - the check times out?
   - the data it needs is missing or empty?
   - the value is one it does not recognize?
   - the setting or secret it depends on is not configured?
   - the item takes a different branch that skips the gate?
3. **Read the code path for each answer. Do not guess.** Look for these patterns:
   - A `catch` block that returns true, returns a default, or just logs.
   - `value || default` where the default means "allowed" or "done".
   - "No answer" turned into "no". A check that can return yes, no, or unknown gets squeezed into two values, and unknown lands on the wrong side.
   - A status column whose default value is the success value, so "never ran" looks like "finished".
   - Failed attempts dropped from a list before a rate is computed, which shrinks the denominator and inflates the rate.
   - A strict pattern match that silently skips anything formatted a little differently.
   - A write API that returns success for invalid input.
   - A gate inside one branch of a flow, when most items take the other branch.
   - A cap or rule that exists in the docs or a prompt but not in code.
4. **Prove it.** For each suspect, feed the gate a bad case (error, empty, unknown, missing config) in a safe environment and record what it did. A finding without a test is a guess. Label it as one.
5. **Rate the damage.** HIGH: money spent, something sent or published, a false claim shown to a customer, data lost. MEDIUM: wrong numbers in a report, work silently skipped. LOW: cosmetic or easily caught.
6. **Rewrite to fail closed.** The rule: only an explicit, positive result opens the gate.
   - Errors and timeouts stop the item and record why.
   - Keep three states where three exist: yes, no, unknown. Never fold unknown into either. When you change a boolean gate to yes, no, or unknown, update every caller so it opens only on an explicit yes.
   - Default statuses mean "not started". Success is written only by the step that succeeded.
   - Failures are recorded and counted, never dropped. A report states how many checks ran and how many failed to run. A check that failed to run is unknown. It is never added to the no count, and never removed from the total.
   - Validate everything first, then do the expensive or visible work. If validation fails, produce nothing.
   - Put the gate before the branch, not inside one side of it.
7. **Make the stop visible.** A gate that fails closed and tells nobody just moves the silence. Each stop writes a record with the reason and raises an alert or lands in a review queue. Optional: the `monitor-for-silence` skill, a companion skill in the same repo, covers this in more depth.
8. **Add a test per fix.** One test that sends the bad case and expects the stop.

## Output

```
FAIL-OPEN GATE AUDIT: <system>

Gates reviewed: <n>

| # | Gate (file or node) | What it guards | Fails open when | Proven by test? | Severity | Fix |
|---|---------------------|----------------|-----------------|-----------------|----------|-----|

Fixes applied
- <gate>: <before> -> <after>, test added: <name>

Still open
- <gate>: <why not fixed, who decides>

Where stopped items go: <record, queue, alert channel>
```

Sort the table by severity, HIGH first.

## What breaks this

- **Auditing only the gates you were told about.** The dangerous ones are the checks nobody thinks of as gates, like a default value or a filter.
- **Trusting the name.** A function called `validate` may validate nothing on its error path.
- **Fixing the happy path.** The fix has to be tested with the bad case, or it is not a fix.
- **Failing closed in silence.** A job that refuses to run because a secret was never set can sit dead for weeks. Fail closed and alert.
- **Failing closed on everything.** A gate that blocks on harmless optional data gets disabled by an annoyed human. Reserve hard stops for what matters and degrade clearly for the rest.
- **Collapsing unknown.** The moment "we could not tell" becomes "no", someone will act on a claim that was never checked.

## Example

A nightly job checks whether each invoice sent that day was delivered, and emails a delivery report. All names and numbers are invented.

```
FAIL-OPEN GATE AUDIT: nightly invoice delivery check

Gates reviewed: 4

| # | Gate (file or node) | What it guards | Fails open when | Proven by test? | Severity | Fix |
|---|---------------------|----------------|-----------------|-----------------|----------|-----|
| 1 | Delivery status lookup | The "delivered" claim per invoice | The mail provider returns an empty status, and the code stores it as "delivered" | Yes, fed an empty status | HIGH | Return delivered, not delivered, or unknown. Store and show unknown as unknown |
| 2 | Report renderer | The report the owner reads | Rendering starts before the run date and customer list are validated, so a stale list still produces a report | Yes, ran with yesterday's list | HIGH | Validate first. On any failed check, send an error and render nothing |
| 3 | Per-run lookup cap | Paid provider calls | The cap exists only in a setup document | Yes, sent a run over the cap | HIGH | Enforce the cap in code and stop the run when it is hit |
| 4 | Delivery rate calculation | The delivery rate in the report | Lookups that failed to run are removed from the list before the rate is computed | Yes, forced 6 of 10 lookups to time out | MEDIUM | Count and report failed lookups. Withhold the rate when too many failed |

Fixes applied
- Delivery status lookup: empty status stored as "delivered" -> stored as unknown, test added: empty_status_is_unknown
- Delivery rate calculation: failed lookups dropped -> failed lookups counted and printed, test added: rate_reports_failed_lookups

Still open
- Report renderer: needs a decision on who gets the error email, owner decides
- Per-run lookup cap: the cap value is not agreed, owner decides

Where stopped items go: a row in the run log with the reason, plus an alert in the owner's team chat channel
```

On finding 4: of 10 lookups, 4 ran and 6 timed out. 3 of the 4 came back delivered. The old report said "3 of 4 delivered, 75 percent". The honest report says "10 invoices: 4 checked (3 delivered, 1 not delivered), 6 could not be checked". The 6 are unknown. They are not counted as not delivered, and they are not dropped from the total.
