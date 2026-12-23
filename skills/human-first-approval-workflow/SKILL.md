---
name: human-first-approval-workflow
description: Designs automations where the agent drafts and a human approves before anything is sent, published, or changed for real, with the approval step designed first and every reviewed item ending in an explicit state. Use when building content pipelines, reply drafting, outreach, publishing queues, CRM updates, or any agent that acts on someone's behalf. Triggers on "human in the loop", "approval queue", "draft and approve", "do not auto-send", "review before it goes out", "what should the agent be allowed to do alone".
---

# Human-first approval workflow

Most automations are built machine-first: get the pipeline working, then bolt a "review" step on at the end. The result is a review screen full of internal IDs, items that vanish between stages, and a preview that does not match what really gets published. This skill reverses the order. You design the human's decision first, then build the machine around it, and you prove the approved thing is what actually went out.

## When to use

- An agent or automation will send messages, publish content, or change records for a person or a business.
- A mistake would be seen by customers, cost money, or be hard to undo.
- An existing review step is being skipped, rubber-stamped, or losing items.

## Procedure

1. **Sort every action into three tiers.** Do this with the owner, in writing, before building.
   - **Runs alone:** reversible, low stakes, and invisible to outsiders (tagging, drafting, sorting, internal notes).
   - **Waits for OK:** visible to outsiders, costs money, or hard to undo (sends, posts, publishing, deletes, payments, changes to live records).
   - **Never:** actions the agent must not take even when asked (for example entering passwords or moving money). List them so nobody has to guess.
   When unsure, use the stricter tier.
2. **Design the approval screen first.** For each "waits for OK" action, write what the human must see to decide in under a minute:
   - The exact thing that will go out, in final form.
   - Who or where it goes to, and when.
   - Why the agent proposes it (the source it is based on).
   - What happens on approve. Show the concrete outcome ("sends now to 1 person", "publishes publicly at 9:00"), not a generic "Confirm".
   Put these first. Keep internal IDs and tracking keys available but out of the way.
3. **Keep the machine linkage intact.** Every draft carries a stable ID, its source record, and where it came from. The human does not need to read them, but the system needs them to match the approval to the exact item.
4. **Give every reviewed item exactly one outcome.**
   - `approved`: goes out as shown.
   - `edited_approved`: the human changed it, and the changed version goes out.
   - `redirected`: useful, but for a different action (file it, turn it into a task).
   - `rejected`: not going out, with a reason picked from a short list.
   Nothing leaves review without one of these. Items waiting too long get flagged. They do not expire silently.
5. **Bind the approval to the content.** Approval applies to the exact version the human saw. If the draft changes after approval, the approval is void and it goes back to review.
6. **Make the default safe.** Everything starts as a draft. No answer means no action. A timeout never counts as a yes.
7. **Separate drafting from sending.** One step writes drafts with status `pending`. A different step sends, and it only reads items with status `approved`. The drafting step has no ability to send.
8. **Notify where the human already is.** Send the review request to the channel they check daily, with the decision in the message or one tap away.
9. **Prove the real path.** A preview is not proof. Send one approved item through the real sender or publisher to a test recipient or test page, and compare the result to what was approved. See the `verify-live-not-local` skill.
10. **Feed the decisions back.** Store rejections and edits with their reasons. Review them regularly to improve the drafts and to decide, per action type, whether anything has earned a move to "runs alone".
11. **Move tiers on evidence, one action type at a time.** Only the owner moves an action to a looser tier, and only after a run of clean approvals for that specific type.

## Output

```
APPROVAL DESIGN: <workflow name>

Tiers
| Action | Tier (alone, waits, never) | Why |
|--------|----------------------------|-----|

Approval screen for <action>
- Shows first: <final content, recipient or destination, timing, source>
- Approve button says: <concrete outcome>
- Hidden but kept: <IDs, source record, provenance>

Outcomes: approved | edited_approved | redirected | rejected (reasons: <list>)
Stale rule: items pending longer than <duration> are flagged to <channel>
Default on no answer: no action

Pipeline
- Draft step: writes <where>, status pending, cannot send
- Send step: reads only status approved, checks the version matches the approved one
- Review request goes to: <channel>

Real-path test: <item sent through the real sender to a test target> -> matches approved version: yes | no
Feedback log: <where edits and rejection reasons are stored>
Review cadence: <how often the owner reviews the feedback log, and who runs the review>
Tier-move rule: <what evidence moves one action type to a looser tier, for example <n> clean approvals in a row, and who signs it off>
```

## What breaks this

- **Approval added last.** The pipeline was built to send, and review is a speed bump people learn to skip.
- **A screen built for the machine.** The reviewer sees IDs and raw fields, cannot judge quickly, and approves blindly.
- **Vague buttons.** "Confirm" hides whether it sends now, schedules, or publishes publicly.
- **Items that disappear.** Skipped drafts with no outcome are lost opportunities and lost evidence.
- **Preview trusted as proof.** The live renderer or sender can behave differently from the preview.
- **Approval not tied to a version.** The text is regenerated after the OK and something unapproved goes out.
- **Silence treated as yes.** Auto-approve on timeout removes the human from the loop.
- **All or nothing trust.** Either everything waits (and the queue is ignored) or everything runs alone. Use the tiers.

## Example

An agent handles replies for a small business's outbound email. Tiers: classifying and tagging replies runs alone. Sending a reply waits for OK. Changing prices or making promises is never. For each interested reply, the agent writes a draft with status `pending` and posts to the owner's team chat: the incoming message, the proposed reply in full, the recipient, and buttons "Send this now to 1 person", "Edit", "Not now (reason)". A separate send step picks up only `approved` drafts and checks the text matches the approved version. Before launch, one approved reply is sent to a test inbox and compared. After a month, the edit log shows that out-of-office acknowledgments were approved unchanged every time, so the owner moves that one reply type to "runs alone".
