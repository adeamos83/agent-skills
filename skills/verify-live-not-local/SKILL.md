---
name: verify-live-not-local
description: Proves a change works on the real deployed system (real URL, real data, real logs) before the agent says it is done. Use after any deploy, config change, migration, automation edit, or integration fix, and whenever the agent is about to report success based only on local runs, passing tests, a preview, or a clean API response. Triggers on "is it live", "did that deploy", "verify in production", "check the live site", "confirm it actually works", "are we done".
---

# Verify live, not local

A change is not done because the code ran on your machine, the tests passed, or the API said 200. It is done when the real system, the one real people use, shows the new behavior. This skill makes you collect that proof before you use the word "done".

## When to use

- You deployed, published, or pushed something and are about to report success.
- You changed a setting, a secret, a schedule, a formula, or an automation.
- You fixed a bug that a user saw on the live system.
- Your only evidence so far is a local run, a test suite, a preview, or a success message.

Skip it only when there is no live system yet. Say so plainly in your report.

## Procedure

1. **Write the claim in one sentence.** Example: "The contact form now saves the phone number." Everything below tests this sentence, not something near it.
2. **Name the live target.** The real URL, the real database, the real workflow. Not a preview link, not a staging copy, not localhost.
3. **Prove the new version is the one running.** Find a marker that could only come from your change: a build ID, a commit hash on a version page, a boot log line with a timestamp later than your deploy started, or new text that did not exist before. A green health check does not count. When a deploy fails, the old version often keeps serving and stays green.
4. **Exercise the real path.** Do what a user or the upstream system would do: load the page, submit the form, send the event, run the job. Use real or realistic data. If the action costs money or reaches real people, use a marked test record or ask first.
5. **Check the last hop, not the first.** Read the record that proves the final step ran: the row in the database, the message in the inbox, the execution log of the last node, the rendered pixel on the page. A 200 at the front door only proves the door opened.
6. **Read the value back from the live system.** Do not trust the write response, and do not trust a read of your own config file. Some systems accept a bad write with a success code and keep the old value.
7. **Match the proof to the claim.** A layout claim needs a screenshot of the live page at the sizes that matter. A cost claim needs the cost counter. A data claim needs the row. A text dump cannot prove a styling claim.
8. **Check one thing that should NOT have changed.** A nearby page, another customer's record, the old flow. One quick look is enough.
9. **Report with the template below.** List what you could not verify. Never round "not checked" up to "works".

## Output

```
LIVE VERIFICATION

Claim: <one sentence>
Live target: <URL, system, or workflow name>
Version proof: <marker you saw, and when>

Checks
1. <action taken on the live system> -> <what you observed> -> PASS or FAIL
2. <last-hop record you read> -> <what it showed> -> PASS or FAIL
3. <thing that should not change> -> <what you observed> -> PASS or FAIL

Not verified: <each item, with the reason>
Verdict: VERIFIED LIVE | PARTLY VERIFIED | NOT VERIFIED
Next step: <only if the verdict is not VERIFIED LIVE>
```

Use "VERIFIED LIVE" only when every check passed and the "Not verified" line is empty or harmless.

## What counts as proof

| Weak signal | Why it fails | Stronger proof |
|---|---|---|
| Tests pass | Tests do not run your deploy glue | The live action produces the live result |
| Health check is green | The old version may still be serving | A boot line or build ID newer than your deploy |
| API returned 200 | Many APIs accept invalid input | Read the stored value back, or see it in the product |
| Webhook returned 200 | It may answer before the work runs | The execution record of the final step |
| Preview looks right | Preview and production can render differently | The published page |
| Config file says so | The running process may hold the old value | Run the thing and watch a counter or log move |
| Dashboard says deployed | Dashboards lag and summarize | A request you made yourself |

## What breaks this

- **Checking a near neighbor.** You verified staging, or a different route, or yesterday's build.
- **Stopping at the first hop.** The request was accepted, so you assumed the rest happened.
- **Trusting the tool's exit code.** Deploy tools can report failure for a deploy that landed, and success for one that never built.
- **Reading logs from the wrong deployment.** Some log commands show the last successful deploy by default. Pass the deployment ID.
- **Only testing the happy path.** One realistic odd input (a long name, an empty field) finds what the demo input hides.
- **No access.** If you cannot reach the live system, do not guess. Give the user the exact check to run and what a pass looks like.

## Example

Task: add a "preferred contact time" field to a booking form for a bike repair shop.

```
LIVE VERIFICATION

Claim: The booking form saves the preferred contact time.
Live target: the public booking page and the production bookings table
Version proof: page footer shows build 4f2c, built 3 minutes after the deploy started

Checks
1. Submitted the live form with a test contact marked TEST -> thank-you page shown -> PASS
2. Read the newest row in the bookings table -> preferred_time = "after 4pm" -> PASS
3. Loaded the old quote form -> still submits, no new field -> PASS

Not verified: the confirmation email (no access to the test inbox)
Verdict: PARTLY VERIFIED
Next step: user checks the test inbox for the confirmation email and that it shows "after 4pm"
```
