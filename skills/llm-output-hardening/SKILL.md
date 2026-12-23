---
name: llm-output-hardening
description: Hardens any code path that consumes model output by treating it as untrusted input, with forced structured output, schema validation, truncation checks, bounded retries, deterministic checks in code, and a safe fallback. Use when building or debugging an AI step whose output feeds code, a database, another model, or a customer. Triggers on "JSON parse error", "the model returned garbage", "x.map is not a function", "structured output", "validate the LLM response", "harden this prompt step".
---

# LLM output hardening

Model output is input from a stranger. It is usually right, sometimes cut off halfway, sometimes the wrong shape, and occasionally confident nonsense. Code that assumes it is always right will crash or, worse, pass bad data along with a success status. This skill puts a checkpoint between the model and everything downstream.

## When to use

- A model's answer is parsed by code, written to a database, or shown to a customer.
- A run crashed on a parse error or a type error after a model call.
- Output quality rules (length, required fields, banned wording) are enforced only by asking nicely in the prompt.
- You are adding a new model step to a pipeline.

## Procedure

0. **If the code already exists, audit it first.** Check it against the Output table below and list each gap before changing anything.
1. **Define the contract.** Write the exact shape you need: field names, types, allowed values, required or optional, length limits. Decide what "unknown" looks like for each field. Use null for "the model could not tell". Never let it share a value with "no" or with empty.
2. **Force the shape at the source.** Use the provider's structured output or forced tool call feature so the model must fill your schema. Do not ask for JSON in prose and then hunt for braces. If you cannot force structured output, parse strictly: accept only bare JSON, and treat anything else (prose around it, code fences) as a failed attempt.
3. **Put field rules inside the schema.** Limits and guidance for a field go in that field's own description in the schema, not only in the system prompt. Models tend to follow the instruction that sits next to the field.
4. **Check for truncation before parsing.** Read the stop reason on every response. If the model stopped because it hit the token limit, the object is incomplete. Treat it as a failed attempt even if it parses. If your client wrapper discards the stop reason, change the wrapper to return it.
5. **Size the token budget from real outputs.** Measure a handful of real responses, including the longest realistic case, and set the limit well above that. If the model reasons before answering, the limit may have to cover the reasoning too.
6. **Validate with a real validator.** Run the parsed object through schema validation in code. A schema library is one option, and hand-written type and range checks are acceptable too. Check types for real: test "is this actually a list", not "is this truthy". A fallback like `value || []` catches null but lets a wrong-typed value straight through.
7. **Run deterministic checks in code.** Anything that can be measured gets measured: length in range, required phrases present, banned phrases absent, numbers inside bounds, links not empty, IDs that exist. Do not ask a second model to judge what a simple function can check.
8. **Retry a bounded number of times, with the miss.** On failure, retry at most 2 or 3 times. Tell the model exactly what was wrong and by how much ("article is 640 words, required 900 to 1,200"). For multi-part jobs, redo only the failing part and keep parts that already passed.
9. **Fall back safely.** After the last retry, do not ship the bad output and do not drop the item silently. Mark it with an explicit failed or needs-review state, keep the reason, and move on to the next item.
10. **Never trim silently.** If text is too long, send it back for a rewrite with the limit stated. If you must cut in code, cut at a sentence boundary. Do not chop mid-word and add dots.
11. **Keep the raw output.** Store the unparsed response next to the parsed result. When someone disputes a result, the raw text settles it. It is also how you debug a parser.
12. **Cap the spend.** Put a maximum number of model calls per item and per run in code, counting retries. A run is one execution of the whole job.
13. **Save real responses as fixtures.** Capture a few real provider responses and run your parser against them in tests. When parsing suddenly returns nothing, re-capture first. The response shape probably moved.

## Output

```
LLM OUTPUT HARDENING: <step name>

Contract: <fields, types, limits, how "unknown" is represented>
Forced structure: <method used> | NOT FORCED (reason)
Token limit: <n>, largest measured output: <n | not measurable>

| Check | In place? | Where | Notes |
|-------|-----------|-------|-------|
| Field rules written in the schema, next to each field | | | |
| Stop reason checked for truncation | | | |
| Schema validation in code | | | |
| Real type checks (no truthy fallbacks) | | | |
| Unknown kept separate from no and empty | | | |
| Deterministic checks (list them) | | | |
| Bounded retry with the measured miss | | | |
| Explicit failed or needs-review state | | | |
| Never trimmed silently (rewrite, or cut at a sentence boundary) | | | |
| Raw output stored | | | |
| Call cap per item and per run | | | |
| Fixture tests | | | |

Changes made: <list>
Gaps left: <list, with reason>
```

## What breaks this

- **Parsing prose.** Stripping code fences and searching for the first brace works until it does not.
- **Trusting a parse.** A cut-off response can still parse, and a list can come back as some other type.
- **Rules that live only in the prompt.** "Keep it under 150 characters" is a request. A length check is a rule.
- **Unlimited retries.** A deterministic failure retried forever is a bill, not a fix.
- **Retrying everything.** Restarting the whole job throws away the parts that were fine.
- **Weakening the rule to pass.** If the output misses the requirement, fail with the real number. Do not quietly lower the bar.
- **Silent drops.** A missing model decision should become a visible rejection, not a gap nobody sees.
- **A model grading a model for facts a function could check.** Slower, costlier, and less reliable.

## Example

A pipeline asks a model to score a web page and return a list of checks. Three runs crash with "filter is not a function". Cause: the response hit the token limit mid-object, so the `checks` field arrived as a partial value that was not a list, and the code's `checks || []` fallback let it through.

Hardening: raise the token limit above the largest measured output, check the stop reason and treat a limit stop as a failed attempt, validate the object against the schema, replace every truthy fallback with a real list check, retry twice with the message "response was cut off, return fewer words per check", and after that mark the page `needs_review` with the raw response saved.
