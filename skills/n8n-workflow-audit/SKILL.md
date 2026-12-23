---
name: n8n-workflow-audit
description: Audits an existing n8n workflow for wasted executions, runaway loops, missing idempotency, missing error handling, and secrets stored in nodes, then returns a findings table ranked by severity with a fix for each. Use when the user shares or points to an n8n workflow and wants it reviewed, explained, made cheaper, or made safe before going live. Triggers on "audit this n8n workflow", "why is n8n using so many executions", "review my workflow", "is this workflow safe to publish", "explain this workflow node by node", "n8n quota is draining".
---

# n8n workflow audit

This skill reviews a workflow that already exists. It answers four questions: what does this workflow do, what does it cost in executions, how could it run away or double-fire, and what happens when something fails. The result is one ranked table the user can act on from top to bottom.

For rules on building a new workflow, use the `n8n-execution-rules` skill. This audit applies those rules to something already built.

n8n's plans and counting rules change. The rules listed in this skill can be quoted as written. Re-check the current n8n docs only when quoting a limit or a count rule that is not listed in this skill, and say when a number is from memory. The count rules this audit relies on were checked against docs.n8n.io in December 2026: a Schedule Trigger counts every time it fires, a polling trigger counts only when it finds new data, a webhook counts every inbound request that activates it, and manual runs, Execute Sub-workflow calls, and error-workflow runs do not count (https://docs.n8n.io/build/understand-workflows/understand-executions). The docs list no plan limits except the free trial's 1,000 executions. Get the limit from the user or their n8n Cloud console.

## When to use

- The user shares workflow JSON, a workflow ID, or asks about a workflow in their instance.
- Execution quota is draining faster than expected.
- A workflow is about to be published and nobody has reviewed it.
- A workflow fired twice, looped, or failed without anyone noticing.

## Procedure

1. **Get the real workflow.** Read the workflow JSON or fetch it from the instance. Audit the nodes and settings, not the workflow's name or description. Descriptions drift from what the nodes do.
2. **Get the execution history if you can.** Use the n8n API executions endpoint, or an n8n MCP executions tool if one is available. Count runs per day, success versus error, and typical duration. Otherwise ask the user for the count. If neither works, say so and mark cost findings as estimates.
3. **Walk it node by node.** In one line each: what the node does, what it reads, what it writes. Give the user this plain-language walkthrough first.
4. **Find the intent before calling something a bug.** Execution timing shows how often something runs, never why. If a schedule looks odd (for example an hourly trigger feeding a time-of-day check), look for a deliberate reason such as time zone handling. Report it as a tradeoff with a cheaper option, not as a mistake.
5. **Audit the trigger and cost.**
   - What type of trigger is it? Is a cheaper type available (a native webhook-based trigger, then a generic webhook, then a native polling trigger, then a schedule)?
   - Estimate executions per month for each trigger. For a schedule, that is 43,200 divided by the interval in minutes (30-day month). Every 5 minutes is about 8,640. Every 15 minutes is about 2,880. Hourly is about 720.
   - How many runs do nothing? Where is the "nothing new" exit, and how many nodes run before it?
   - Does one run process a whole batch, or one item per run?
   - Does it call another workflow through a webhook when Execute Sub-workflow would do?
   - Is a polling or schedule interval under 1 hour? If so, is there a written reason (a sticky note, or the user's answer)? If not, report it and ask for the reason.
6. **Audit runaway risk.** Keep two cases apart. An in-run loop with no exit is one execution that never ends, and the workflow timeout catches it. A trigger feedback loop is a workflow that writes to what its trigger watches, so every run starts another and the quota drains.
   - Does it write to the same resource its trigger watches? If so, are its own writes tagged and filtered right after the trigger?
   - Does every loop and every pagination have an explicit exit or a cap?
   - Does it call itself, directly or through another workflow? Is there a run counter that stops it? If the counter uses workflow static data (`$getWorkflowStaticData('global')` in a Code node), note that static data is not saved on manual or test runs, so the counter is unproven until a published, triggered run has been seen to stop (https://docs.n8n.io/build/code-in-n8n/cookbook/built-in-methods-and-variables-examples/getworkflowstaticdata, checked December 2026).
   - Is a workflow timeout set? In the workflow JSON this is `settings.executionTimeout`. If the key is absent, no timeout is set at workflow level. An instance default may still apply, so list it under "Still to check by the user".
   - Are schedule units correct (seconds versus minutes)?
7. **Audit duplicates and idempotency.**
   - For webhooks: is there a dedupe on event ID or a stable hash at the start? Does it respond right away, before heavy work, so the sender does not time out and retry?
   - Does any HTTP or write node run once per input item when it should run once in total?
   - Do Merge nodes with more than two inputs have the input count set?
   - Do writes use upsert or a unique key, so a retry updates instead of duplicating?
8. **Audit error handling.**
   - Is a shared error workflow attached? In the workflow JSON this is `settings.errorWorkflow`. If the key is absent, none is set at workflow level. An instance default may still apply, so list it under "Still to check by the user". Does that error workflow have no error workflow of its own?
   - Is Retry On Fail used only on network and API nodes, with 2 to 3 tries, and not on errors that will never succeed (400, 401)?
   - Is Retry On Fail combined with an On Error "Continue" option on the same node? The docs do not say how the two interact, so report it as MEDIUM, noted as an unverified interaction ("untested combination"), not as a confirmed bug, and recommend a test with a forced failure.
   - Do validation failures stop the run, or slide through because On Error is set to a Continue option?
   - Whether anyone would know if the workflow stopped running entirely cannot be answered from the JSON. List it under "Still to check by the user".
9. **Audit secrets and structure.**
   - Are any keys, tokens, or passwords typed into Code nodes, HTTP headers, URLs, or parameters instead of credentials? Report the node name only. Never print the value.
   - Is test data still pinned?
   - Is the user holding the production webhook URL (`/webhook/`), not the test URL (`/webhook-test/`)?
   - Are nodes named by what they do?
   - For high-volume workflows, is "Save successful production executions" set to "Do not save" in the workflow's Settings? (https://docs.n8n.io/deploy/use-n8n-cloud/configure-cloud/manage-your-data, checked December 2026)
10. **Rank and write fixes.** CRITICAL: can loop, double-charge, double-send, or leak a secret. HIGH: wastes a large share of quota, or fails with nobody told. MEDIUM: fragile or wasteful but contained. LOW: naming and tidiness. Every finding gets one concrete fix naming the node and the setting.
11. **Do not change the live workflow without the user's OK.** Present the table first. If asked to apply fixes, change one thing at a time, keep the workflow unpublished while editing where possible (unpublish is also called deactivate), test with a manual run, and prefer disabling a node over deleting it when its purpose is unclear.

## Output

```
N8N WORKFLOW AUDIT: <workflow name>

What it does
1. <node name>: <one line>
2. <node name>: <one line>

Cost
- Trigger: <type>, fires <how often> (one line per trigger)
- Estimated executions per month: <n> (measured from history | estimated from config)
- Runs that do nothing: <n or percent>
- Plan limit, if known: <n>

Findings
| # | Severity | Area | Node | Problem | Fix |
|---|----------|------|------|---------|-----|
| 1 | CRITICAL | Runaway | <node> | <what can go wrong> | <exact change> |
| 2 | HIGH | Cost | <node> | <what it wastes> | <exact change> |

After the fixes
- Estimated executions per month: <n>
- Still to check by the user: <credentials, instance default timeout and error workflow, whether anyone would know if the workflow stopped running, items the agent could not see>
- Recheck the execution count 24 hours after publishing.
```

Areas: Cost, Runaway, Duplicates, Errors, Secrets, Structure. Sort by severity, most severe first.

## What breaks this

- **Auditing the description.** The label says "daily sync" and the trigger says every minute.
- **Calling intent a bug.** An odd schedule may be on purpose. Read the nodes around it first.
- **Cost findings with no numbers.** "Uses a lot of executions" is not a finding. Give the monthly count.
- **Fixes without a node name.** "Add error handling" cannot be acted on. Name the node and the setting.
- **Trusting a 200.** A webhook that responds on receipt returns 200 before the work runs. Check the execution record of the last node.
- **Pausing half a pipeline.** If the workflow is one side of a two-part system, pausing it leaves the other side firing and failing.
- **Printing secrets.** Report where a secret sits, never what it is.
- **Editing live without asking.** An audit reads. Changes need a yes.

## Example

A workflow named "New order sync" uses a Schedule Trigger every 5 minutes, fetches orders from a store API, checks for new ones after four transform nodes, then writes to a spreadsheet and posts to chat. All names and numbers here are invented.

```
N8N WORKFLOW AUDIT: New order sync

What it does
1. Schedule Trigger: fires every 5 minutes
2. Fetch orders: calls the store API with a token typed into a header
3. Four transform nodes: rename fields, format dates, compute totals, sort
4. IF new orders: stops the run when no order is newer than the last one seen
5. Append row: adds each new order to a spreadsheet
6. Post to chat: sends one message per new order

Cost
- Trigger: Schedule Trigger, fires every 5 minutes
- Estimated executions per month: 8,640 (estimated from config, no history access)
- Runs that do nothing: most of them, about 300 new orders per month per the user
- Plan limit, if known: not given by the user

Findings
| # | Severity | Area | Node | Problem | Fix |
|---|----------|------|------|---------|-----|
| 1 | CRITICAL | Secrets | Fetch orders | API token typed into a header parameter | Move it to an n8n credential and rotate the token |
| 2 | HIGH | Cost | Schedule Trigger | About 8,640 executions per month, most with no new orders | Use the store's webhook trigger. Expected: one execution per order |
| 3 | HIGH | Errors | Workflow settings | No error workflow attached | Attach the shared error workflow that alerts the team channel |
| 4 | MEDIUM | Duplicates | Append row | A retry appends the same order twice | Switch to update-or-append keyed on order ID |
| 5 | MEDIUM | Cost | IF new orders | The "nothing new" check sits after four nodes | Move it to directly after the fetch |

After the fixes
- Estimated executions per month: about 300, one per order
- Still to check by the user: the plan limit, and that the store can send order webhooks
- Recheck the execution count 24 hours after publishing.
```
