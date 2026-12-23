---
name: monitor-for-silence
description: Adds or reviews monitoring that alerts when an expected event does NOT happen, instead of only alerting on known errors. Use for scheduled jobs, unattended pipelines, automations, sync jobs, agents that run on a timer, and anything nobody watches all day. Triggers on "it stopped and nobody noticed", "silent failure", "heartbeat", "dead man's switch", "how would we know if this stops", "add monitoring", "why did nothing run".
---

# Monitor for silence

Error alerts only catch the failures someone thought of in advance. The costly failures are the quiet ones: the disk fills, a token expires, a schedule is paused, a machine sleeps, and the system simply stops producing anything. No error fires, because nothing is running to fire it. This skill makes you alert on the missing output itself. One "nothing has happened for too long" check catches every cause of silence at once.

## When to use

- A job or pipeline runs without a person watching it.
- An outage was found late because nothing reported it.
- A system has error alerts but no proof-of-life check.
- You are setting up a new scheduled job or automation.

## Procedure

1. **Name the healthy output.** What does this system produce when it works? A new row, a file, a log line, a sent message, a finished run record. Pick the output closest to the end of the pipeline. A heartbeat from the first step proves only that the first step is alive.
2. **Measure the normal rhythm.** Look at real history. How often does the output appear, and what is the longest normal gap (nights, weekends, quiet seasons)?
3. **Set the silence window.** Start at two to three times the longest normal gap. For bursty systems, use a longer window and accept later detection. Write the reason next to the number.
4. **Build the check outside the thing it watches.** The check must survive the failures it is looking for. If it lives on the same server, the same scheduler, or the same account, it dies with the patient. Use a different host or service.
5. **Send the alert to a place the person actually reads.** Ask which channel they check daily. An alert in a tool they open once a month is the same as no alert. Do not add a new app if they already have one that works.
6. **Say what is wrong and what to look at.** The message names the system, how long it has been silent, when the last healthy output was, and the first place to check.
7. **Add repeat control.** One alert when silence starts, a reminder at a sensible interval (for example daily), and one "recovered" message. A problem that alerts every five minutes gets muted and then ignored.
8. **Tell "alive and failing" apart from "idle".** If the system reports a status, check that too. A job that still checks in but ends in error every time looks healthy from outside. Count successful outputs, not check-ins.
9. **Handle planned pauses.** When something is paused on purpose, record the reason and the date where the monitor can see it, and pause every half of the pipeline. A pause on one side leaves the other side running and failing.
10. **Test by causing silence.** Stop the output on purpose (or point the check at an empty source) and confirm the alert arrives in the real channel. Check the last hop: the message on the person's screen, or the delivery record. A successful request to the alert service is not proof it was delivered.
11. **Keep cause alerts as extra detail.** Disk space, quota, and error-rate alerts are still useful. They explain why. The silence check tells you that.

## Output

```
SILENCE MONITOR: <system name>

Healthy output: <what, where it appears>
Normal rhythm: <how often>, longest normal gap <duration> (from <history looked at>)
Silence window: <duration>, because <reason>

Check
- Runs from: <host or service, separate from the watched system>
- Runs every: <interval>
- Query: <how it finds the latest healthy output>
- Counts: successful outputs only | check-ins (explain if check-ins)

Alert
- Channel: <where>, confirmed with the user: yes | no
- Message: "<system> silent for <duration>. Last output <time>. Check <first place to look>."
- Repeat: first alert at <window>, reminder every <interval>, recovery message on return

Planned pauses: <how a pause is recorded and where>
Test: <how silence was forced> -> alert seen in channel at <time> -> PASS | FAIL
Secondary cause alerts: <disk, quota, error rate, or none>
```

## What breaks this

- **The watcher shares a fate with the watched.** Same machine, same scheduler, same expired account.
- **Watching the wrong end.** The trigger fires every hour, but the final write has failed for a month.
- **A window copied from somewhere else.** Too tight and it cries wolf on weekends. Too loose and it finds out next week.
- **Alerts nobody reads.** The channel was chosen by the builder, not the reader.
- **Never tested.** An alert path that has never fired is a guess.
- **Trusting a status label.** "Done" may be the default value for rows that were never processed. "Error" messages can be stale and point at the wrong cause. Check timestamps.
- **Alert fatigue.** No repeat control, so the alert is muted the first time it is noisy.

## Example

A content pipeline on a small server runs every hour or two around the clock. Each run writes a run record, and some runs also write a draft to a shared workspace. The server's disk fills, its database shuts down, and nothing is written for more than a week. No alert exists, so nobody knows.

Fix: the healthy output is "a new successful run record in the last 6 hours". A run record appears every hour or two and the longest normal gap in the history is under 3 hours, so the window is 6 (twice the longest normal gap). A small check on a separate automation service reads the latest run time every hour and posts to the team chat channel the owner reads daily: "Content pipeline silent for 6 hours. Last run 02:10. Check server disk and database first." Reminder once a day, plus a recovery note. To test it, the agent pauses the pipeline for one window and confirms the message appears in the channel. A disk-space alert is added too, as a secondary detail.
