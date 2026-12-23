# Project Work Journal

This folder is a narrative memory of the project. It is maintained during AI-assisted work so that a future collaborator (or our future selves) can understand what happened without access to the original conversations.

## What the journal preserves

Each daily journal explains:

- what we were trying to accomplish and why;
- how the work and thinking developed;
- what was changed or produced;
- which decisions were made;
- what we learned;
- which reusable frameworks or mental models emerged;
- where things stood when the work stopped.

The goal is not to reproduce chat transcripts. It is to create a concise, self-contained story supported by structured evidence.

## Files

```text
changelog/
  README.md              This guide
  index.json             Dates, tags, and framework discovery index
  YYYY-MM-DD.md          The context-complete daily narrative
  YYYY-MM-DD.json        Structured events and framework evidence
```

The Markdown file is the primary reading experience. The JSON file supports accurate regeneration, searches, and long-term framework tracking.

## Frameworks

The journal can recognize reusable patterns that emerge during work even when nobody explicitly announces a framework. It records whether each framework was explicitly created, inferred from patterns, or adapted from an existing model. Inferred ideas remain clearly labeled and can mature, change, or be retired over time.

## Useful requests

- "Where did we leave off?"
- "Tell me the story of today's work."
- "What did we learn today?"
- "What frameworks emerged this week?"
- "Show how this framework evolved."
- "Show me everything related to authentication."
- "Create a monthly synthesis for my notes."

## Conventions

- `changelog/` is relative to the repository root.
- Daily files use the repository or user's local date and record the timezone.
- Narratives may be revised as the day develops; event evidence is append-oriented.
- Inferred frameworks are never presented as if the user explicitly endorsed them.
- Reasons, outcomes, and learnings are never fabricated.

## Should this folder be committed?

Usually, yes. Committing it lets the project's reasoning, decisions, and accumulated mental models travel with the code. Follow the repository's own privacy and version-control policies.
