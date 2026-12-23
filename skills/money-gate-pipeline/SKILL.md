---
name: money-gate-pipeline
description: Designs or reviews a pipeline so that every step that spends real money or does something that cannot be undone sits behind an explicit gate of cheap checks, with a hard budget cap per item and per run. Use when building or auditing lead pipelines, AI enrichment or research flows, bulk sends, paid API fan-outs, or any automation where one bad input could run up a bill. Triggers on "money gate", "cost gate", "budget cap", "stop wasting API spend", "gate the expensive step", "why is this pipeline so expensive".
---

# Money gate pipeline

Most pipelines treat every item the same. They run the expensive work first and find out later that half the items were duplicates, junk, or impossible to act on. A money gate fixes the order. Cheap, boring checks run first. An item must pass all of them and be marked "cleared to spend" before any costly or irreversible step is allowed to touch it.

## When to use

- A pipeline calls paid AI models, paid data providers, or paid rendering per item.
- A pipeline sends email, texts, posts, payments, or anything that cannot be pulled back.
- A bill came in higher than expected and nobody can say which step caused it.
- You are about to add "just a little" paid work early in a flow.

A gate is not worth it when almost every item passes the cheap checks anyway. If 95 out of 100 pass, the gate adds moving parts and saves almost nothing. Say so instead of building it.

## Procedure

1. **List every step and price it.** For each step write the cost per item and whether it can be undone. Use real numbers from the provider's pricing page or past bills. If you do not know a number, write "unknown" and go find it. Never invent a cost.
2. **Sort the steps into two zones.** Pennies zone: free or nearly free, and reversible (dedupe, format checks, lookups you already pay a flat fee for, verification). Dollars zone: paid per item, slow, or irreversible (model research, page or asset builds, sends).
3. **Draw the gate between the zones.** The gate is one named state on the item, such as `verified` or `cleared`. Only the last cheap check can set it. Every dollars-zone step starts by reading it and refuses to run without it.
4. **Order the cheap checks by what kills the most items for the least cost.** Duplicates first, then "can we even use this" checks, then the check that proves the final action is possible (for a send, that the address is deliverable).
5. **Give every failure its own end state.** Use plain names like `rejected_duplicate`, `rejected_not_a_fit`, `rejected_unreachable`. Someone reading the data cold should see why an item stopped without opening a notes field.
6. **Treat unclear results as not passed.** "Pending", "unknown", and "probably" do not open the gate. Hold the item and retry later.
7. **Put hard caps in code, above the gate.** A maximum spend per item, a maximum number of paid calls per request, and a maximum per run or per day. A typo in an input field must not be able to spend hundreds. When a cap is hit, stop and record it. Do not quietly continue.
8. **Make paid steps safe to retry.** Before a paid call, check a shared record (database row, job table) for work already done or in flight for that item. An in-memory check is not enough once two copies of the service are running.
9. **Record what was spent.** Each paid step writes the item, the step, and the cost. This is how you answer "what did that cost" without guessing.
10. **For irreversible steps, add a human or a dry run.** First run in draft mode and show what would be sent. See the `human-first-approval-workflow` skill.
11. **Check the math.** Estimate items in, pass rate at the gate, cost per passed item, and savings compared to the ungated order. State the estimate and which numbers are measured and which are guesses.

## Output

```
MONEY GATE PLAN: <pipeline name>

Steps
| # | Step | Zone | Cost per item | Reversible | End state if it fails |
|---|------|------|---------------|------------|-----------------------|

Gate state: <name>, set only by step <#>
Steps that require the gate: <list>

Caps (enforced in code)
- Per item: <amount>
- Per request or batch: <count or amount>
- Per day or run: <amount>
- When a cap is hit: <what happens, who is told>

Unclear results policy: <what "pending", "unknown", and "probably" do: held, retried after <interval>, never passed>
Retry safety: <where the "already done or in flight" check lives>
Dry run for irreversible steps: <which steps run in draft first, who reviews the draft, what releases the real run>
Spend log: <where each paid step records cost>

Estimate
- Items in per <period>: <n> (measured | guess)
- Expected pass rate at gate: <percent> (measured | guess)
- Cost per passed item: <amount>
- Saved versus ungated order: <amount per period>

Open questions: <unknown prices, unclear policies>
```

## What breaks this

- **Gate creep.** "Light research" slips below the gate to make the cheap checks smarter. Now you are paying before the gate again.
- **A gate that is only documentation.** If the paid step does not read the gate state itself, the gate does not exist.
- **Soft passes.** Treating "unknown" as "fine" lets the worst items through.
- **Caps in a prompt or a config comment.** A cap that is not enforced in code is a wish.
- **One reject bucket.** A single "disqualified" state hides which check is doing the work and which is broken.
- **Dedupe that lives in memory.** A retry lands on another instance and you pay twice.
- **Made-up prices.** A confident wrong cost number leads to a wrong design. Look it up.

## Example

An outbound email pipeline researches each company with a paid model, builds a custom page, then discovers many addresses bounce.

Reordered with a gate: remove duplicates (free), drop companies outside the service area (free), verify the email address is deliverable (fractions of a cent). Only then set `verified`. Research and page build refuse any item that is not `verified`. Items that fail land in `rejected_duplicate`, `rejected_not_a_fit`, or `rejected_unreachable`. Caps: one research run per item, a fixed number of items per day, and a per-day spend ceiling that pauses the pipeline and alerts the owner. If 4 in 10 addresses fail verification, roughly 4 in 10 research runs are no longer paid for.
