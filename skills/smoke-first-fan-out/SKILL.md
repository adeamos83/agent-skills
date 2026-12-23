---
name: smoke-first-fan-out
description: Makes the agent run one item all the way through the real system before copying a pattern across a batch. Use when about to create many similar things (workflows, migrations, pages, records, API calls, sub-agents, bulk edits) or to process a large list in one go. Triggers on "do this for all of them", "fan out", "run the batch", "build the other ten", "bulk update", "apply it everywhere".
---

# Smoke first, fan out later

When you build twenty copies of something before any one of them has run, every shared mistake is now twenty mistakes. A wrong column name, a wrong setting, a wrong assumption about the real system: you pay for each one twenty times. This skill makes you prove one copy end to end against the real environment, fix what breaks, and only then make the rest.

## When to use

- You are about to create several similar things from one template or one mental model.
- You are about to run the same operation over a list: rows, files, contacts, pages, repos.
- You are about to launch parallel sub-agents that all follow the same brief.
- The work has already been fanned out, and the first live run just failed. (Jump to step 8.)

It matters less when the items share almost nothing. The more structure they share, the more this saves.

## Procedure

1. **Name what the copies share.** Write down the shared parts: the schema they write to, the names and variables they use, the auth they rely on, the prompt or template they come from. These are where one bug becomes many.
2. **Pick one representative item.** Choose a typical one, not the easiest one. If one item exercises the most shared parts (it reads, writes, and calls out), pick that.
3. **Build that one item completely.** Not a stub. The whole thing, as it would ship.
4. **Run it against the real environment.** Real database, real services, real credentials, real input shape. Passing a validator or a linter is not a run. If the run needs secrets or permissions you do not have, finish the structure and ask the user for that one activation step. Do not skip the run.
5. **Check the result at the far end.** Read back what was written. Confirm the last step ran, not just the first. See the `verify-live-not-local` skill.
6. **Sort every defect into a class.** For each thing that broke, ask "would the other copies have this too?" Label it SHARED (template, naming, schema, auth, assumption) or LOCAL (only this item).
7. **Fix shared defects at the source.** Update the template, the glossary, the brief, or the helper, not just this one copy. Rerun the smoke item until it is clean.
8. **If the copies already exist, audit the siblings.** For each SHARED defect, search every sibling for the same class of problem and fix them all. Do not wait for each one to fail on its own.
9. **Fan out in steps.** One item, then a small batch (3 to 5), then the rest. Check the small batch for problems that only show up with more than one item: duplicates, rate limits, ordering, items that fire once each when they should fire once in total.
10. **Report before the full run.** Use the template. State what was proven and what the batch will do.

## Output

```
SMOKE REPORT: <what is being fanned out>

Shared structure: <schema, names, auth, template the copies have in common>
Smoke item: <which one, and why it is representative>
Environment: <the real systems it ran against>

Run result: PASS | FAIL after <n> attempts
Far-end check: <what was read back, and where>

Defects found
| # | Defect | Class (SHARED or LOCAL) | Fixed where |
|---|--------|-------------------------|-------------|

Fan-out plan
- Small batch: <n items> -> checks: <duplicates, limits, ordering>
- Full run: <n items>, <cost or time estimate if known>
- Stop rule: <what makes you halt the batch>

Not proven by the smoke: <anything the single item could not show>
```

## What breaks this

- **Treating validation as a run.** A workflow that saves cleanly can still fail on its first real input.
- **Smoking the easy item.** The simple case passes and hides what the typical case would have shown.
- **Fixing the copy, not the template.** The next copy is born with the same bug.
- **Building from a stale reference.** If every copy was written from an old description of the schema, they are all wrong in the same way. Check the real schema before writing against it.
- **"I cannot run it without credentials."** Structure and secrets are separate. Build and check the structure, then ask the user to supply the secret for one real run.
- **Skipping the small batch.** Some bugs need two items to exist: duplicate writes, per-item requests that should have been one request, collisions on a unique key.
- **No stop rule.** A batch that keeps going after the third identical failure wastes time and money.

## Example

Task: create twelve automation workflows that all write to the same leads database.

The agent builds the first workflow fully and sends one real test record through it. The run fails three ways: the workflow uses a column name from an old glossary, a request node fires once per input row and writes duplicates, and a variable is read from the wrong namespace. All three are SHARED. The agent fixes the glossary and the workflow template, reruns until the row lands correctly, and reads it back from the database. Then it builds three more, runs them together to check for collisions, and only then builds the remaining eight. Three bugs were fixed once each. Without the smoke run they would have been fixed twelve times each.
