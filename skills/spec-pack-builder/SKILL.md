---
name: spec-pack-builder
description: Turns a messy automation request into a build pack, a small folder of plain files (scope, shared names and data contract, per-phase specs, exact copy, test cases, open decisions, builder rules) that another agent or person can build from one phase at a time without guessing. Use before building CRM automations, multi-workflow systems, messaging sequences, or anything too big for one prompt. Triggers on "write a spec for this", "build pack", "turn this into a plan another agent can build", "spec this automation", "hand this off to a builder", "break this into phases".
---

# Spec pack builder

A big automation request usually arrives as a voice note, a call transcript, and a few old documents that disagree with each other. Hand that to a builder and they will fill the gaps by guessing: invented field names, rewritten copy, made-up timings. A build pack removes the guessing. It is a folder of small files where every name, message, rule, and test is written down once, every unknown is listed as an open decision, and the builder is told to work one phase at a time in draft.

## When to use

- The work spans several workflows, pipelines, or message sequences.
- Someone else (an agent or a person) will do the building.
- The sources conflict or have gaps.
- A wrong guess would reach real customers.

For a single small workflow, a one-page spec is enough. Do not build a pack for it.

## Procedure

1. **Collect the sources and rank them.** List every input (notes, transcripts, existing copy, diagrams, current system). Decide which wins when two disagree, and write that order down. Mark outdated sources as "do not use".
2. **Inventory what already exists.** Before designing anything, list what is already in the target system: fields, tags, stages, workflows, templates. Do this read-only. Note clashes and near-duplicates.
3. **Write the scope.** One page: what is being built, for whom, what is explicitly out, and how you will know it is finished.
4. **Write the shared names and data contract.** One file that names every field, tag, stage, status, variable, and workflow, with its type and allowed values. Every other file uses these names exactly. This is what stops near-duplicates.
5. **Split the build into phases, in order.** Each phase is something that can be built and tested on its own. Phase 0 is always the read-only inventory. Setup comes before the workflows that depend on it.
6. **Write one spec per phase.** For each: trigger, entry conditions, steps in order, branches, exit conditions, what it reads and writes (using the shared names), and what happens when data is missing.
7. **Lock the copy.** Put every customer-facing message in its own file, word for word, with placeholders. Add a placeholder map from each placeholder to the real merge field. The builder pastes. The builder does not rewrite.
8. **Write the open decisions list.** Every question you could not answer from the sources gets a numbered entry: the question, the options, who decides, and which phase it blocks. Never fill a gap with a plausible guess. Anything that depends on an open decision stays in draft.
9. **Write test cases and acceptance checks per phase.** Concrete inputs and expected results, including bad cases: missing field, empty link, duplicate entry, a contact who opts out mid-sequence. State how test records are marked so they are never mistaken for real ones.
10. **Write the builder rules.** One file that tells the builder how to work, starting with the read order. Use the template below.
11. **Add a build log.** An empty table the builder fills in: date, phase, item, ID in the target system, status, notes.
12. **Check the pack.** Every name used in a phase spec exists in the shared names file. Every message in a spec exists in the copy files. Every placeholder is in the map. Every gap is an open decision. No secrets anywhere in the folder.

## Output

A folder with this layout:

```
<project>-build-pack/
  README-BUILDER.md        builder rules and read order
  00-start-here.md         folder map and phase order
  01-scope.md              what is in, what is out, definition of done (read first)
  02-shared-names.md       fields, tags, stages, statuses, variables, workflow names
  03-open-decisions.md     numbered questions, options, owner, phase blocked
  04-testing.md            how test records are marked, go-live checklist
  phases/
    00-inventory.md        read-only: what exists, clashes found
    01-<phase name>.md     trigger, steps, branches, data read and written, tests
    02-<phase name>.md
  copy/
    <phase>-copy.md        exact message text with placeholders
    placeholder-map.csv    placeholder -> real merge field
  BUILD-LOG.md             date, phase, item, system ID, status, notes
```

`README-BUILDER.md` must contain these rules:

```
1. Read in this order: 01-scope first, then the rest of this file, 00-start-here, 03-open-decisions, 02-shared-names, then the phase you are on.
2. Build one phase at a time. Finish and test a phase before starting the next.
3. Inventory before you change anything. Phase 0 is read-only. Report clashes before creating anything.
4. Everything starts in draft. Do not publish, send a real message, or enroll a real record without the owner's explicit OK.
5. Test only on records marked as test records.
6. Never invent. No made-up prices, results, timings, fields, or rules. If it is missing, check 03-open-decisions. If it is not there, add it and keep that piece in draft.
7. Copy is pasted, not rewritten. Only swap placeholders using the map. If copy looks wrong, flag it.
8. Use the names in 02-shared-names exactly. Do not create near-duplicates.
9. No blank values go out. Before any step sends, publishes, or writes to a live record, check that every placeholder, link, and required value is filled. If one is empty, skip that item and flag it for the owner.
10. Secrets stay out of this folder.
11. Source order when files disagree: <ranked list>.
12. After each phase, report: what was built (names and IDs), test results per check, anything blocked (with the decision number), and what you need from the owner.
```

## What breaks this

- **Designing before the inventory.** The pack names a field that already exists under a slightly different name, and now there are two.
- **Guesses dressed as specs.** A confident timing or rule that nobody decided. Open decisions exist to catch these.
- **Copy inside the step specs.** It gets paraphrased. Keep copy in its own files.
- **Phases that cannot be tested alone.** If phase 3 can only be checked after phase 6, the phases are cut wrong.
- **No source order.** The builder finds two versions of a message and picks the wrong one.
- **Only happy-path tests.** The empty link and the duplicate entry are what break in production.
- **One giant document.** A builder working on phase 4 should need three small files, not a 60-page scroll.

## Example

An invented case. A music school wants "automatic reminders when lesson blocks are about to run out" and supplies a voice memo, an old document of reminder emails, and a half-set-up scheduling tool. The pack: scope (current students only, trial lessons out); shared names (8 fields, 5 tags, 4 statuses); phase 0 inventory, which finds an existing tag named almost the same as a planned one; phases for first reminder, second reminder, and lapsed follow-up; copy files with 9 messages and a placeholder map; 5 open decisions, including "is the existing tag reused or replaced" and "how many days before the block ends does the first reminder go"; and tests such as "student with no email on file gets no message and is flagged for the owner". The builder reads the scope, starts at phase 0, and builds nothing until the tag clash is decided.
