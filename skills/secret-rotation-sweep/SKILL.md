---
name: secret-rotation-sweep
description: Runs an ordered sweep after an API key, token, or password leaks or needs rotating, finding every place it lives (env files, source code, git history, CI, deploy platforms, automation tools, logs), swapping in the new one, verifying live, and proving the old one is dead. Use when a secret was exposed, committed, pasted somewhere public, or is due for rotation, or when a provider bill spikes for no known reason. Triggers on "rotate this key", "I leaked a secret", "key was committed", "compromised API key", "unexpected API bill", "revoke the old key".
---

# Secret rotation sweep

A shared secret lives in more places than anyone remembers. Rotate it in a hurry and you either miss a copy (the leak stays open) or revoke too early (things break). This skill is an ordered sweep: find every copy, swap, verify with real calls, revoke, and prove the old secret no longer works.

## Safety rules for the agent

- Never print, log, or paste a full secret. Refer to it by name plus its last 4 characters.
- Never put a secret in a commit, a chat message, a URL, or a file that is tracked by git.
- The human creates and revokes keys in the provider's dashboard. You find copies, prepare changes, and run checks.
- Search with commands that show file names and line numbers, not the matching secret text.

## When to use

- A secret was committed, pasted into a chat or ticket, shown on screen, or found hardcoded.
- Usage or billing on a key looks wrong.
- A person with access left, or a rotation is due.

## Procedure

1. **Pick the mode.**
   - **Emergency** (someone else is using the key right now, spend is climbing): revoke first, accept the outage, then do steps 2 to 11 to recover (step 8 is already done). Also set a spend limit at the provider.
   - **Planned** (exposed but no sign of abuse, or routine rotation): revoke last, so nothing breaks.
2. **Identify the exact secret.** Name, provider, last 4 characters, and the provider's own key ID if it has one. Usage exports often list keys by internal ID, not by the secret's characters, so you may need the dashboard to match them.
3. **Inventory every copy.** Check each of these and write down what you find, including "checked, none":
   - Local env files in every project that might use it
   - Source code (hardcoded values, including client and mobile apps)
   - Git history, not only current files
   - CI and CD secrets
   - Hosting and deploy platform variables, for every environment
   - Automation tools and their stored credentials
   - Serverless functions and scheduled jobs
   - Logs, error trackers, and build output
   - Docs, tickets, chat messages, and shared notes
   - Other people's machines and password managers
   Also note every consumer that sets the secret but never reads it. Those can be removed instead of rotated.
4. **Create the new secret and test it alone.** The human creates it. Make one cheap real call with it before touching anything. A bad new key swapped everywhere breaks everything at once.
5. **Swap local copies.** Replace hardcoded values with environment variables as you go. Stop tracking any env file that is in git.
6. **Swap production copies and redeploy.** Update each platform's variables. Redeploy the existing build where the platform allows it, so you ship the new secret without shipping unrelated unfinished code.
7. **Verify each consumer with a live call.** For every row in the inventory, trigger real behavior that uses the secret and confirm it works. Many platforms will not show a stored secret back to you, so behavior is the only proof. A dashboard that says "updated" is not proof.
8. **Revoke the old secret.** The human revokes it at the provider (already done in emergency mode).
9. **Prove the old one is dead.** Make a call with the old secret and confirm an authentication error. Then watch the provider's usage for the old key ID and confirm it stays flat.
10. **Close the hole that leaked it.** Add ignore rules for env files, remove hardcoded values, add a secret scanner or pre-commit check, and set a spend limit and usage alert. A secret in git history is burned for good. Rotation is the fix. Rewriting history is optional cleanup, and does not replace it.
11. **Write the ledger.** Use the template. No secret values in it.

### If you are not sure the key leaked

Work it out by elimination. From the provider's usage export, describe the suspicious traffic: which key ID, which model or endpoint, how many requests, which hours (check the export's time zone). Then check each known consumer's own records for that window. If no consumer's activity can explain the volume, treat the key as stolen and use emergency mode.

## Output

```
SECRET ROTATION LEDGER

Secret: <name>, <provider>, old ends ...<last 4>, new ends ...<last 4>
Mode: EMERGENCY | PLANNED
Reason: <what happened>

| # | Location | Found? | Swapped | Live check | Result |
|---|----------|--------|---------|------------|--------|
| 1 | <project env file> | yes | yes | <call made> | PASS |
| 2 | <deploy platform, production> | yes | yes | <behavior triggered> | PASS |
| 3 | <git history> | yes | n/a | n/a | burned, rotation covers it |
| 4 | <CI secrets> | checked, none | n/a | n/a | n/a |

Old secret revoked: <time, by whom>
Old secret dead: <call made> -> <auth error seen> -> PASS | FAIL
Leak source: <how it got out>
Prevention added: <ignore rules, scanner, spend limit, alerts>
Manual steps left for the human: <stores the agent could not reach>
```

## What breaks this

- **Revoking before the inventory in planned mode.** Every forgotten copy becomes an outage.
- **Waiting to revoke in an emergency.** Every minute costs money. Take the outage.
- **Searching only current files.** History, logs, and old branches hold copies too.
- **Trusting the dashboard.** "Variable saved" does not mean the running service has it. Redeploy and call it.
- **One environment swapped, another forgotten.** Preview and staging often hold the same key.
- **Stores you cannot read.** Some tools never expose saved credentials through their API. List them as manual steps instead of assuming they are fine.
- **Skipping step 9.** If you never tried the old key, you do not know it is dead.
- **Printing the secret while hunting for it.** A search that prints matches writes the secret into your terminal history and logs.

## Example

An illustrative case, with invented counts. An AI provider key is found hardcoded in a mobile app and may be public. No strange usage yet, so mode is PLANNED. The inventory finds it in a handful of project env files, a couple of deploy platforms, an automation tool, and the git history of more than one repo. One web app sets the variable but no code reads it, so it is removed there. The human creates a new key. One test call passes. The agent swaps the local files, moves the hardcoded value to an environment variable, and untracks a committed env file. The human updates the platform variables and the automation tool's credential. Each service is redeployed and called once. The human revokes the old key, a call with it returns an authentication error, and a spend limit is set.
