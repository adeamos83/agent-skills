---
name: n8n-execution-rules
description: Rules for designing, editing, or reviewing n8n workflows so they do not waste executions or run away. Use whenever the user asks to build, change, debug, or review an n8n workflow, choose a trigger, set up a webhook, add polling or a schedule, or asks why their n8n execution quota is draining. Covers trigger choice, how executions are counted, polling guards, webhook idempotency, runaway protection, error handling, and go-live checks.
---

# n8n execution rules

Read this before designing, editing, or reviewing any n8n workflow. The goal is workflows that are cheap on executions, safe from loops, and easy to debug.

n8n's plans and counting rules change. The facts marked with a doc link below were checked against docs.n8n.io in December 2026. Anything the docs did not state is listed under "Unverified, check the docs" at the end, and is not to be quoted as fact. If the user's plan or the current docs say otherwise, the docs win. Say so when you rely on a number.

## How executions are counted (paid plans, cloud or self-hosted)

Source for this whole section, checked December 2026: https://docs.n8n.io/build/understand-workflows/understand-executions

- Only production executions count toward the plan's execution quota: runs started automatically by a trigger, a schedule, or polling.
- **Schedule Trigger:** 1 execution every time it fires, regardless of outcome. That includes runs with nothing to do and runs that fail.
- **Native polling trigger** (the docs give Google Drive Trigger as the example): 1 execution only when new data is found. Polls that return no results do not count.
- **Webhook:** 1 execution for every inbound request that activates the trigger, including requests with an empty body.
- **Does not count:** manual runs from the editor, sub-workflows called with Execute Sub-workflow (only the parent run counts), error-workflow runs, polls that return no data, and malformed or rejected webhook requests that fail before the workflow starts.
- **Counts, by the webhook rule above:** calling another workflow through Webhook + HTTP Request. The docs do not name this case. It follows from "every inbound request that activates the trigger".

## 1. Choose the trigger in this order

1. An app-native trigger node that uses webhooks.
2. The generic Webhook node.
3. An app-native polling trigger node.
4. Schedule Trigger, only for jobs that are truly time-based (daily report, nightly sync) or when no trigger node exists.

Never default to "Schedule Trigger + HTTP Request + IF anything new?" when a native trigger exists.

Before building, state three things: **the trigger type, why, and the estimated executions per month.**

Reference: every 5 minutes is about 8,640 per month. Every 15 minutes is about 2,880. Hourly is about 720. Compare that to the user's plan limit. Do not quote a plan limit from memory. The docs list no plan limits except the free trial's 1,000 executions, and point to the pricing page instead (https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial, checked December 2026). Ask the user for their limit, or have them read it from the Overview page of the n8n Cloud console, which shows the plan and execution usage.

## 2. If polling or scheduling is unavoidable

- Use the longest interval the business can accept. Anything under 1 hour needs a written reason.
- One run should process everything new since the last run (a batch), not one item per run.
- Store a cursor or timestamp, or use Remove Duplicates with "Remove Items Processed in Previous Executions".
- Put the "nothing new" IF or Filter right after the fetch, so empty runs exit after 1 or 2 nodes.
- Mark items processed at the source (mark read, add a label, set a status column).
- Optional hybrid: a webhook as the primary trigger, plus an infrequent (hourly or daily) reconciliation poll.

## 3. Every webhook

- Reject health checks, retries, and irrelevant events as early as possible, before heavy work starts. Use the Webhook node's own filtering options where available. Otherwise put an IF or Filter node directly after the trigger.
- Enable "Ignore Bots" where relevant.
- Validate, then **respond immediately** (200 or 202) before heavy work, so the sender does not time out and retry.
- Add idempotency at the start: dedupe on the event ID or a stable hash (Remove Duplicates, a Data Table, or a database unique key for money-critical flows).
- Ask senders to batch when possible. One request with 500 rows is 1 execution. 500 requests is 500.
- Give the user the **production** URL (`/webhook/`), not the test URL (`/webhook-test/`), and remind them to publish.

## 4. Runaway-execution guards

- Never write to the same resource the trigger watches, unless writes are tagged and filtered out right after the trigger.
- Every loop needs an explicit exit (a `$runIndex` check or a max-iterations counter). Cap pagination.
- Self-calling or recursive flows need a run counter that throws after N runs. Two places to keep it:
  - A data table (a Data Table node reads the count at the start and upserts it at the end). Data tables keep their data in test runs.
  - Workflow static data, read in a JavaScript Code node with `$getWorkflowStaticData('global')`. Static data is not saved on manual or test runs. It is saved only when the workflow is published and started by a trigger or webhook, so a manual run cannot prove the counter works. The docs call it experimental and say it may be unreliable under high-frequency executions. Source, checked December 2026: https://docs.n8n.io/build/code-in-n8n/cookbook/built-in-methods-and-variables-examples/getworkflowstaticdata
- Set a workflow timeout in Workflow Settings on every production workflow.
- Double-check Schedule Trigger units (seconds versus minutes) before publishing.

## 5. Errors and retries

- Attach one shared error workflow (Error Trigger, then an alert) to every production workflow. It costs no quota.
- The error workflow itself must NOT have an error workflow assigned.
- Use Retry On Fail only on network and API nodes: 2 to 3 tries, 1 to 5 seconds wait. Do not retry 400 or 401 responses.
- Avoid combining Retry On Fail with an On Error "Continue" option on the same node until you have tested that the retries still run. How the two settings interact is not stated in the docs (see "Unverified, check the docs").
- The On Error setting has three options: Stop Workflow, Continue, and Continue (using error output). Use a Continue option only for optional steps. Use the Stop And Error node to fail the run on purpose when validation fails. Sources, checked December 2026: https://docs.n8n.io/build/understand-workflows/workflow-components/work-with-nodes and https://docs.n8n.io/build/flow-logic/handle-errors-gracefully

## 6. Structure, secrets, testing

- Split reusable or heavy logic into sub-workflows (Execute Sub-workflow).
- Name nodes by what they do. Add one sticky note per section explaining why it exists.
- Secrets live in n8n credentials only. Never in Code nodes or parameters.
- Test with manual runs and pinned data. Remind the user to unpin before publishing.
- For high-volume or heartbeat workflows, open the workflow's Settings and change "Save successful production executions" to "Do not save". "Save failed production executions" is a separate setting, so failed runs can still be kept. Source, checked December 2026: https://docs.n8n.io/deploy/use-n8n-cloud/configure-cloud/manage-your-data

## 7. After go-live

- Remind the user to check the execution count 24 hours after publishing.
- If quota is draining: unpublish the workflow first (unpublish is also called deactivate), then debug.

## When reviewing an existing workflow

Use the `n8n-workflow-audit` skill. It holds the full audit checklist and the findings table.

## Unverified, check the docs

Looked for on docs.n8n.io in December 2026 and not found. Do not state these as fact. Check the current docs or the user's own account first.

- **What happens when the plan's execution quota runs out.** The docs describe what counts toward the quota. They do not say whether new executions fail, queue, or are refused, or whether triggers keep firing. (The docs do describe admin-set workflow execution limits, which are a separate feature: when one is reached, n8n refuses new counted executions before they start and creates no execution record. Source: https://docs.n8n.io/administer/policies-and-limits/limit-workflow-executions)
- **The Starter plan's monthly execution limit.** The docs give no number and send readers to the pricing page. The only execution figure in the docs is the free trial's limit of 1,000 executions.
- **Whether Retry On Fail is skipped when an On Error "Continue" option is set on the same node.** The docs describe each setting separately and say nothing about the combination. Test it on the user's n8n version before relying on either behavior.
- **Overage pricing on any plan.**
