# Agent Skills

Fourteen small skills for Claude Code and other agents that read `SKILL.md` files. Each one fixes a problem that keeps showing up in real engineering and automation work.

## Engineering reliability

| Skill | What it fixes |
|---|---|
| [verify-live-not-local](skills/verify-live-not-local/SKILL.md) | Agents say "done" because tests passed or an API returned 200. This makes them prove the change on the real deployed system first. |
| [money-gate-pipeline](skills/money-gate-pipeline/SKILL.md) | Pipelines pay for AI work on items that were never usable. This puts cheap checks and hard budget caps in front of every paid or irreversible step. |
| [smoke-first-fan-out](skills/smoke-first-fan-out/SKILL.md) | One bug gets copied into twenty workflows before any of them runs. This makes the agent prove one item end to end before building the rest. |
| [monitor-for-silence](skills/monitor-for-silence/SKILL.md) | A job stops and nobody notices for days because no error fired. This adds an alert for expected output that goes missing. |
| [fail-open-gate-audit](skills/fail-open-gate-audit/SKILL.md) | Checks quietly pass when they error or have no data. This finds those checks and makes them fail closed and say so. |
| [llm-output-hardening](skills/llm-output-hardening/SKILL.md) | Model output gets trusted, then crashes the run or ships bad data. This adds forced structure, validation, bounded retries, and a safe fallback. |
| [secret-rotation-sweep](skills/secret-rotation-sweep/SKILL.md) | A leaked key gets rotated in one place and stays live in five others. This sweeps every copy, verifies live, and proves the old key is dead. |

## AI agent workflows

| Skill | What it fixes |
|---|---|
| [n8n-execution-rules](skills/n8n-execution-rules/SKILL.md) | Agents build n8n workflows that burn your execution quota or loop forever. This makes them pick the cheapest trigger, estimate monthly executions, and add runaway guards. |
| [n8n-workflow-audit](skills/n8n-workflow-audit/SKILL.md) | Nobody knows what an existing n8n workflow costs or how it could break. This returns a ranked findings table with a fix for each problem. |
| [changelog](skills/changelog/SKILL.md) | Project history lives in old chats nobody can find. This keeps a narrative work journal in the repo that a new reader can follow. |
| [session-handoff](skills/session-handoff/SKILL.md) | Starting a new chat means re-explaining everything. This produces one copy-paste block that carries the goal, decisions, corrections, and next step. |
| [resumable-stage-workflows](skills/resumable-stage-workflows/SKILL.md) | A long job fails near the end and starts over, paying twice. This splits it into saved stages that resume from the last good checkpoint. |
| [human-first-approval-workflow](skills/human-first-approval-workflow/SKILL.md) | Agents send or publish things nobody approved. This designs the approval step first, so the agent drafts and a human decides. |
| [spec-pack-builder](skills/spec-pack-builder/SKILL.md) | Builders guess at field names, copy, and rules from a messy request. This turns the request into a build pack another agent can follow phase by phase. |


## Install

Copy the skill folders you want into your skills directory.

```bash
git clone https://github.com/adeamos83/agent-skills.git
```

```bash
cp -r agent-skills/skills/n8n-execution-rules ~/.claude/skills/
```

Use `~/.claude/skills/` for every project, or `.claude/skills/` inside one project. Restart your agent session so it picks the skill up.

## Using them

Each skill lists its trigger phrases in the `description` at the top of its `SKILL.md`. Ask in plain words and the agent picks the skill up. A few examples:

- "Is it live?" after a deploy runs **verify-live-not-local**.
- "Audit this n8n workflow" runs **n8n-workflow-audit**.
- "Rotate this key" runs **secret-rotation-sweep**.
- "Handoff" at the end of a session runs **session-handoff**. Fill in its `Working with` section once with your own details.

**changelog** is opt-in per repository. It writes only after you ask it to start, or after you add a line to the repository's agent instructions that turns it on.

## Notes

- The n8n counting rules and setting names were checked against docs.n8n.io in December 2026, and each one carries its doc link. The skills quote no plan limits, because the docs do not list them. What the docs did not confirm sits in an "Unverified, check the docs" section in `n8n-execution-rules`. n8n changes its plans, so both n8n skills tell the agent to defer to the current docs.
- `session-handoff` only outputs text. It never writes files.
- `secret-rotation-sweep` never prints a full secret. Creating and revoking keys stays with you.
- `n8n-workflow-audit` reads first. It changes a live workflow only after you say yes.

## License

MIT. See [LICENSE](LICENSE).
