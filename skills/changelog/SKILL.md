---
name: changelog
description: Maintain an opt-in, self-contained narrative work journal for a repository. Capture meaningful work, decisions, learnings, and emergent frameworks during coding conversations, then synthesize them into daily stories that a reader can understand without the original chat. Use when repository instructions activate the changelog, or when the user asks to log, recap, summarize, resume, extract learnings, or review project history.
---

# Narrative Changelog

Maintain a repository-local project memory that explains the work as a coherent story. The primary artifact is `changelog/YYYY-MM-DD.md`: a reader with no access to the original conversation should understand what the team was trying to accomplish, what happened, why it happened, what was produced, what was learned, which reusable frameworks emerged, and what remains open.

Structured data in `changelog/YYYY-MM-DD.json` is supporting memory. It preserves events and framework candidates so the narrative can be regenerated and queried without relying on chat history.

## Activation boundary

Write automatically only when at least one of these is true:

- Repository-level instructions explicitly activate this skill.
- A `changelog/index.json` created by this skill already exists.
- The user explicitly asks to start or update the changelog.

Do not create a changelog merely because this skill is installed globally. Reading and summarizing an existing changelog is always allowed when the user asks.

Treat `changelog/` as relative to the repository root. Never interpret it as the filesystem path `/changelog/`.

## The context-complete test

Before finishing a narrative, verify that an unfamiliar reader could answer:

1. What were we trying to accomplish?
2. Why did it matter?
3. What did we actually do?
4. How did the thinking or implementation develop?
5. What decisions did we make, and why?
6. What did we learn?
7. Did a reusable framework or mental model emerge?
8. What artifacts or changes exist now?
9. What remains unresolved or should happen next?

If the log requires the original chat to answer those questions, add the missing context. Summarize; do not reproduce the transcript turn by turn.

## Capture, then synthesize

Use two layers:

### 1. Capture evidence

After a meaningful unit of work, add one compact event to today's JSON file. A unit of work is defined by a shift in purpose, not by each file edit. Capture:

- what happened;
- the user's stated reason, or `"(no explicit reason given)"`;
- relevant files or artifacts;
- decisions and their rationale;
- non-obvious learnings;
- tags;
- evidence of a possible reusable framework.

Do not add events for formatting-only changes, passive exploration, passing tests that add no understanding, or repeated edits within the same unit.

### 2. Synthesize the story

After updating the evidence, refresh today's Markdown narrative. Integrate the new event with the day's prior events and explain relationships between them. Do this before ending a turn that completes a meaningful unit of work; do not wait for the user to request a recap.

The Markdown is a living daily synthesis, not an append-only rendering of event objects. Preserve facts from earlier events when rewriting it. Never invent motivations, outcomes, or consensus.

## Detect emergent frameworks

Watch for reusable reasoning patterns even when the user never calls them a framework. Signals include:

- the same reasoning pattern appearing across different questions;
- a repeatable sequence of steps;
- a useful distinction or taxonomy;
- evaluation criteria or a decision rule;
- a diagnostic method;
- a principle that generalizes beyond the immediate task;
- several observations combining into a reusable mental model.

When a pattern may be reusable, capture a framework candidate in JSON while the evidence is fresh. During synthesis, include it when it is substantial enough to help a future reader. Do not force ordinary observations into frameworks.

Clearly distinguish provenance:

- `explicit`: the user or team deliberately named or endorsed it;
- `inferred`: the pattern was recognized from the conversation;
- `adapted`: an existing framework was modified for this context.

Use cautious language for inferred candidates. Do not claim that the user endorsed an inferred framework. Track maturity as `candidate`, `emerging`, `established`, `revised`, or `retired`.

A useful framework description includes its name, problem, core idea, components, applicability, limitations, origin, maturity, and concrete evidence from the work that produced it.

Frameworks differ from learnings: a learning is a discovered fact or insight; a framework is a reusable way to reason, decide, diagnose, or act.

## Daily JSON format

Use this schema for new day files:

```json
{
  "schema_version": 2,
  "date": "2026-09-07",
  "timezone": "America/New_York",
  "updated_at": "2026-09-07T16:30:00-04:00",
  "events": [
    {
      "id": "evt-20260907-163000",
      "timestamp": "2026-09-07T16:30:00-04:00",
      "summary": "Fix the CSV export so rows with empty optional fields are kept",
      "reason": "Exports had fewer rows than the on-screen table",
      "files_changed": ["src/export/csv.ts", "tests/export/csv.test.ts"],
      "commit_hash": null,
      "tags": ["export", "bugfix"],
      "decisions": [
        {
          "decision": "Write an empty cell for a missing optional field instead of skipping the row",
          "rationale": "The row count in the export must match the table the user sees"
        }
      ],
      "learnings": [
        "The row filter treated an empty optional field as an invalid row."
      ],
      "framework_evidence": [
        "A failing test that reproduced the short export was written before the export code was changed."
      ]
    }
  ],
  "frameworks": [
    {
      "id": "fw-reproduce-then-fix",
      "name": "Reproduce, Then Fix",
      "status": "candidate",
      "origin": "inferred",
      "confidence": "medium",
      "problem": "A bug fix that was never reproduced cannot be shown to have fixed anything.",
      "core_idea": "Write a failing test that shows the bug, then change the code until the test passes.",
      "components": ["Reproduce with a test", "Find the cause", "Fix", "Keep the test"],
      "use_when": "Fixing a bug that users reported and that can be triggered on demand.",
      "limitations": "Seen once so far. Bugs that cannot be triggered on demand need another method.",
      "evidence_event_ids": ["evt-20260907-163000"]
    }
  ]
}
```

Requirements:

- Use the user's or repository's local timezone when known; otherwise use the system timezone and record its IANA name or UTC offset.
- Include an offset in every timestamp.
- Generate stable, unique event and framework IDs. If an ID collides, add a short suffix.
- Use repository-relative paths.
- Reuse existing tags when practical.
- Use `null` for `commit_hash` when the relevant changes are uncommitted. Do not interpret `null` as proof that work is unfinished.
- Preserve existing events and framework history when updating a day.

## Daily narrative format

Write `changelog/YYYY-MM-DD.md` as natural prose using the smallest set of sections that tells the day's story. Normally include:

```markdown
# Daily Work Journal: YYYY-MM-DD

## Today in brief
A compact account of the day's purpose and outcome.

## Where we started
The necessary project and problem context for an unfamiliar reader.

## How the work unfolded
A coherent narrative of the investigation, implementation, pivots, and reasoning.

## What we completed
Concrete outcomes, changes, and artifacts.

## Decisions and why
Consequential choices and their rationale.

## What we learned
Specific, non-obvious insights.

## Frameworks that emerged
Reusable models, including origin and maturity. Omit if none emerged.

## Where things stand
Current state, unresolved questions, and credible next steps.
```

Adapt headings to the work rather than filling empty sections. Use bullets for scannable outcomes, but use prose for the narrative. Include enough background to stand alone without bloating the log with routine mechanics.

Mention important artifact paths and commit hashes when they help a future reader locate the work. Never treat a current `HEAD` hash as proof that it contains a particular change; record a hash only when the relevant files are clean and the association is clear.

## Repository index

Maintain `changelog/index.json` as a discovery aid:

```json
{
  "schema_version": 2,
  "last_updated": "2026-09-07T16:30:00-04:00",
  "timezone": "America/New_York",
  "tags": {
    "export": ["2026-09-07"],
    "bugfix": ["2026-09-07"]
  },
  "frameworks": {
    "fw-reproduce-then-fix": {
      "name": "Reproduce, Then Fix",
      "status": "candidate",
      "days": ["2026-09-07"]
    }
  },
  "days": ["2026-09-07"]
}
```

Deduplicate dates and keep days chronological. The index narrows searches; daily JSON remains the source of truth.

## Setup

On the first authorized write:

1. Create repository-relative `changelog/` if missing.
2. Copy `references/changelog-readme-template.md` to `changelog/README.md`.
3. Create today's JSON file.
4. Create today's narrative Markdown.
5. Create or update `changelog/index.json`.

Re-read the current JSON immediately before writing and preserve additions made by other sessions or agents. If concurrent changes make a safe merge unclear, stop and explain the conflict rather than overwriting history.

## Reading and querying

At the start of a session in an activated repository, read the most recent daily narrative to recover context. Keep any acknowledgment short.

When the user asks to recap, extract learnings, find a topic, review frameworks, or generate a periodic synthesis, read `references/queries.md` and follow the relevant pattern.

## Integrity rules

- Never fabricate reasons, learnings, framework evidence, agreement, or completion.
- Separate observed facts from interpretation.
- Label inferred frameworks as inferred.
- Prefer a concise but context-complete story over a transcript or chronological dump.
- Keep raw events factual enough that a later synthesis can reinterpret them accurately.
- Treat daily narratives as editable syntheses and raw events as append-oriented evidence.
- If the user's later correction conflicts with the log, preserve the correction and revise the synthesis.

## References

- `references/changelog-readme-template.md`: copied into a repository when initializing the journal.
- `references/queries.md`: retrieval, framework-review, and multi-day synthesis patterns.
