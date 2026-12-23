# Narrative changelog query patterns

Read this reference when retrieving or synthesizing project history. Daily Markdown files are the best source for narrative understanding; daily JSON files are the source for precise filtering, evidence, and framework metadata.

## Where did we leave off?

Read the most recent daily narrative and, when necessary, its JSON evidence. Explain:

- the goal and why it mattered;
- the latest meaningful outcome;
- the current state;
- unresolved questions or credible next steps.

Do not infer that a `null` commit hash means unfinished. Present uncertainty honestly.

## What did we do today?

Use today's Markdown narrative as the foundation. Give a compact retelling of the arc, not a grouped list of atomic events. Include the most consequential outcomes, decisions, learnings, and frameworks. Link or name important artifacts when helpful.

## Extract today's learnings

Read today's JSON and narrative. Deduplicate overlapping insights, preserve enough context to make each insight understandable, and group only when grouping improves comprehension. Distinguish factual discoveries from broader interpretations.

## What frameworks emerged?

Read the day's `frameworks` array and the evidence events it references. For each substantial framework, present:

- name and maturity;
- whether it was explicit, inferred, or adapted;
- the problem it addresses;
- core idea and components;
- when it is useful;
- limitations;
- the work that caused it to emerge.

Use cautious phrasing for inferred frameworks. If evidence is thin, call it a candidate rather than polishing it into false certainty.

## Show everything about a topic

Use `index.json` to identify candidate days by exact or closely related tags, then search the daily JSON and narratives for the topic and related terms. The tag index narrows the search; it is not proof that all relevant entries have been found.

Present a chronological synthesis with enough context to explain how the thinking changed across days. Include important decisions, reversals, learnings, frameworks, and artifacts. Do not merely concatenate entries.

## Weekly or multi-day synthesis

Read each daily narrative in the requested range and consult JSON when details need verification. Produce a higher-level story:

1. What goals shaped the period?
2. How did the work evolve?
3. What was completed?
4. Which decisions or pivots mattered?
5. What cumulative learnings emerged?
6. Which frameworks appeared, matured, changed, or were retired?
7. Where did the period end?

Avoid repeating each daily summary. Explain relationships and development across time.

## Framework history

Use `index.json.frameworks` to find relevant days, then follow the stable framework ID through their JSON files. Explain how its name, components, status, evidence, or limitations changed. Do not merge similarly named frameworks unless the evidence supports that they are the same model.

## What is unfinished?

Use explicit statements in `Where things stand`, unresolved questions, and event content. A missing commit hash is not evidence of incomplete work. Present inferred follow-ups as candidates and let the user confirm them.

## Empty or missing history

If the repository has no changelog or no entries in the requested range, say so plainly. Do not reconstruct history from guesswork. If activation is authorized, offer to begin with the next meaningful unit of work.
