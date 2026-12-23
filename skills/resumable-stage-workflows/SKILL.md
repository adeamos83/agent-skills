---
name: resumable-stage-workflows
description: Designs or refactors a long, slow, or paid job into named stages with saved state, so it can resume from the last good checkpoint after a failure instead of starting over and paying twice. Use for scheduled pipelines, multi-step AI generation, backfills, scrapes, batch imports, and any job that can be interrupted by a crash, a timeout, a sleeping machine, or a network drop. Triggers on "make this resumable", "it failed halfway", "add checkpoints", "do not redo the finished part", "retry only the failed step", "the job died overnight".
---

# Resumable stage workflows

A long job that keeps its progress only in memory loses everything when it fails at minute 40. Then it starts over, redoes the slow parts, and pays again for the paid parts. This skill splits the job into stages, saves the result of each stage the moment it succeeds, and makes every stage safe to run twice. After a failure, the job picks up at the first stage that is not done.

## When to use

- A job takes more than a few minutes, or calls paid or rate-limited services.
- A job runs unattended, on a schedule, or on a machine that can sleep or restart.
- One failed item currently throws away the finished items around it.
- People rerun the whole thing by hand when part of it breaks.

Do not checkpoint every tiny function. Put boundaries around work that is expensive, slow, or depends on something outside your control. Each checkpoint adds state to store and clean up.

## Procedure

1. **Cut the job at handoff points.** A good boundary is a place where a complete, useful result exists: "sources collected", "draft written", "images generated", "published". Aim for 3 to 7 stages.
2. **Give each run and each stage a stable ID.** The run ID comes from the input, not the clock: the date being processed, the batch name, the source record ID. Rerunning the same input must produce the same ID, so the job finds its own earlier work.
3. **Use exact inputs.** A stage that reads "today" or "latest" gives a different answer when it is resumed tomorrow. Pass the exact date, cursor, or record list into the run and store it.
4. **Save each stage's output as soon as it succeeds.** Write it to durable storage (a file, a database row, an object store) before the next stage starts. In a loop, save each item when it finishes, not all items at the end.
5. **Track state with at least five values.** `pending`, `running`, `done`, `failed`, and `empty`. Keep `empty` (ran fine, found nothing) separate from `failed` (could not run) and from `pending` (never ran). If a source can be down, add `unavailable`. The default for a new record is `pending`, never `done`.
6. **Make every stage safe to run twice.** Before doing work, check whether this stage's output for this run ID already exists and is valid. For writes to outside systems, use a stable request ID or look up the record first, so a retry updates instead of duplicating. If a network error hides whether a write landed, check before sending again.
7. **Resume from the first stage that is not `done`.** On start, load the run's state, skip finished stages, and continue. Allow starting from a named stage for manual reruns.
8. **Retry only what failed, a bounded number of times.** Retry the failed stage or item 2 or 3 times with a wait between tries. Do not retry errors that will never succeed (bad input, bad auth, a code bug).
9. **Keep failures as records.** A failed stage stores its error, its input, and the time. Do not delete the evidence, and do not overwrite good earlier output with a later failure.
10. **Merge, do not overwrite.** When a rerun produces a partial result, merge it into existing state. "Applied" means the output has been written to the place it is for (sent, published, or saved to the system of record), not only saved as a checkpoint. Work that has not been applied yet must survive the rerun.
11. **Alert after the retries run out.** Send one message that names the run, the stage, and the error. See the `monitor-for-silence` skill for jobs that may not start at all.
12. **For jobs on personal hardware, handle sleep.** Hold a keep-awake lock while running, and on wake check for a run stuck in `running` with an old timestamp and resume it.
13. **Verify the final result where it is meant to live.** The run is `done` when the output is confirmed in the system of record, not when the last function returned.

## Output

```
STAGE PLAN: <job name>

Run ID rule: <how the ID is built from the input>
Exact inputs stored: <date, cursor, record list>
State store: <where state and stage outputs are saved>

| # | Stage | Output saved to | Safe to rerun because | Costs money? | Retry limit |
|---|-------|-----------------|-----------------------|--------------|-------------|

States used: pending, running, done, failed, empty <, unavailable>
Resume rule: <how the job finds where to continue>
Merge rule: <how a partial rerun is merged into existing state, and which saved output is never overwritten>
Stale "running" rule: <after how long a running stage counts as dead>
Failure alert: <channel and message>
Final check: <what is read from the system of record to mark the run done>
Cleanup: <when old state and outputs are removed>
```

## What breaks this

- **Run IDs built from the current time.** The resumed job cannot find its earlier work and starts from zero.
- **Saving only at the end.** Nine good items are lost because the tenth failed.
- **Two states where five are needed.** If "nothing found" and "could not check" look the same, the job either skips real work or redoes finished work forever.
- **A stage that is not safe to repeat.** The retry sends the email twice or creates a second record.
- **A stuck `running` flag.** The process died mid-stage and the flag blocks every later run. Add a timeout rule.
- **Retrying a code bug.** Retries fix flaky networks. They do not fix wrong code. Fail fast and report.
- **Overwriting on rerun.** A partial rerun replaces a complete earlier result.
- **No cleanup.** Old checkpoints pile up until storage fills.

## Example

A nightly job collects articles from five sources, summarizes them with a paid model, generates three images, and publishes a digest. Today a failure on image three loses everything.

As stages: `collect` (one saved file per source), `summarize`, `images` (each image saved when it finishes), `publish`. The run ID is the digest date. On a rerun, `collect` and `summarize` are `done` and are skipped, `images` finds two saved images and makes only the third, and `publish` first looks up whether a digest for that date already exists. A source that returned nothing is `empty`. A source that timed out is `failed` and is retried twice. If the laptop slept mid-run, the next start sees a `running` stage older than 30 minutes and resumes it. The run is marked `done` only after the published digest is read back.
