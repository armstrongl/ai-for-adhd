# AutoADHD reuse review

December 10, 2026

Copy the plumbing of [AutoADHD](https://github.com/uetzel/AutoADHD), not its agent team. It is strong at capture, live feedback, and approval queues, but it does not have the check, close, and learn steps that the [unified loop design](../research/ai-adhd-systems-findings.md) depends on. This review is based on the repository as it was in April 2026, so details can differ in later versions. AutoADHD has an MIT license.

## At a glance

AutoADHD has parts for the first four steps of the loop. The last three steps, where the design expects the most value, have nothing to copy. Eight of its agents work on the knowledge base or on the system itself, not on the loop.

## Copy

These parts are small, deterministic, and match a principle in the design. You can reuse them with few or no changes. All paths are in `Meta/scripts/` unless the link shows other.

| Part | What it does | Where it fits in your loop | Files |
| --- | --- | --- | --- |
| Live progress message | The bot edits one Telegram message as each stage completes: received, transcribed, extracting, complete, or failed. | Inbox. You get feedback without a second message. | [update-voice-progress.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/update-voice-progress.sh), [vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py) |
| Local voice capture | Whisper transcribes on the local machine. A watcher picks up audio files from a drop folder. | Inbox | [process-voice-memo.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/process-voice-memo.sh), [watch-voice-drop.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/watch-voice-drop.sh) |
| File-based approval queue | Each request is a file in `pending/`. Approval moves it to `executing/` and then `completed/`. The move is atomic, so a double tap does nothing, and a failure moves the file back. | Approval gate | [Architecture.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Architecture.md#operations-protocol), [vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py) |
| Lock folders | A job makes a lock folder before it runs. A lock is broken when its process is dead, or when it is older than 15 minutes, even if its process still runs. | Deterministic core, with one change: a lock must not expire while its job still runs. Then two jobs cannot write the same files at once. | [lib-agent.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/lib-agent.sh) |
| Heartbeat check | Checks that each scheduled job ran in its expected window, and puts failures in the brief. | Measure use. A silent failure becomes visible. | [heartbeat-check.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/heartbeat-check.sh) |
| Cost log | Writes tokens, cost, and duration of each model run to a JSONL file. | The cost limit that the MVP needs from day one | [invoke-agent.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/invoke-agent.sh) |
| Delete guard | A git pre-commit hook blocks deletes in protected folders. | Git snapshots of memory files | [pre-commit-guard.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/pre-commit-guard.sh) |
| Frontmatter validator | Checks the YAML fields of each note against known types. | Memory files. Bad writes fail early. | [validate-frontmatter.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/validate-frontmatter.py) |
| Snooze field | A `snooze_until` date hides a task until that date. | Check-in loop (the "snooze" answer) | [vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py) |
| Provenance and locked fields | Each fact records its source and the agent that wrote it. Fields that you lock cannot be changed by an agent. | Memory files | [README.md](https://github.com/uetzel/AutoADHD/blob/main/README.md#note-types) |
| ADHD design checklist | Seven questions for each new feature, such as "Does this work if the user ignores it for a week?" | A review step before you add a feature | [README.md](https://github.com/uetzel/AutoADHD/blob/main/README.md#adhd-friendly-design-checklist) |

## Adapt

These parts have the right idea but conflict with a principle in the design. The most important change is the approval gate. The README says that the tiers are "code-enforced", but each agent runs as `claude --dangerously-skip-permissions` with full shell access ([invoke-agent.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/invoke-agent.sh)). The only hard check is a git hook, and its guard for control files is active only when `VAULT_AGENT_CONTEXT` is set, which two runners do ([pre-commit-guard.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/pre-commit-guard.sh)).

| Part | What AutoADHD does now | Change for your system | Principle |
| --- | --- | --- | --- |
| Approval tiers | Silent, notify, and gate tiers are rules in prompts and specs. Agents can run any shell command. The Gmail app password is a plain file in the home folder that agents can read ([send-email.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/send-email.sh)). | Give each LLM call only the tools it needs, with [Claude Code permission rules](https://docs.anthropic.com/en/docs/claude-code/settings). Keep send credentials in plain code that the LLM cannot reach. That code sends only after it finds an approval record. | Approval levels; deterministic core |
| Bot access | The bot answers any chat until you set a chat ID ([vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py)). | Fail closed. Do not start the bot without an allowed user ID. | Security |
| Morning check-in | Sends the top 3 tasks with a next step. The footer shows "N open actions, N stale", and the score adds 70 points for overdue tasks ([run-task-enricher.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/run-task-enricher.sh), [vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py)). | Keep the limit of 3 and the next step. Remove the counts. Do not show or weight "overdue". | Capacity limit; no shame |
| `/next` command | Shows the one task with the highest score, with `/done` and `/snooze` links ([vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py)). | Add the first physical step and a 10 to 25 minute timebox. Accept done, snooze, or not today. | One next action |
| Task splitting | Splits a task into steps of 5 minutes or less and shows only the next step. A decompose mode makes one file per step with dependencies ([Task-Enricher.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Agents/Task-Enricher.md)). | Keep the 5-minute steps and the "show only the next one" rule. Do not make a file or a graph for each step. | One next action |
| Daily briefing | A "newspaper" with three tiers (needs you, what's new, just happened) and all open actions ([Briefing.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Agents/Briefing.md)). The author says that it is too long. | A brief that you can read in 30 seconds: 3 tasks or fewer, the first step of each, and one decision. | Capacity limit; too much output |
| Stale task detection | Marks tasks that are open for more than 7 days or mentioned 3 or more times, and nudges about them ([vault-bot.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/vault-bot.py)). | Use the same rule as input to the evening close: drop, tomorrow, or later. Archive a task after 3 ignored nudges, as the author also wants. | No shame; recovery mode |
| Model routing | One config file maps each agent to a model, with a fallback chain ([agent-runtimes.conf](https://github.com/uetzel/AutoADHD/blob/main/Meta/agent-runtimes.conf)). | Keep the idea for your few prompts. Add a hard monthly cost limit that stops runs. | Cost |
| Advisor chat | A chat agent with full vault context, quick triage on Haiku, and deep modes ([Advisor.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Agents/Advisor.md)). | Use the quick triage path for stuck mode only: one small next action, no follow-up questions. | One next action; no sycophancy |
| Scheduling | macOS `launchd` jobs at fixed times. Some scripts use macOS-only `date` and `stat` flags. | Keep `launchd` only if the host is a Mac that stays on. Fixed times are for the brief and the close, not for cues. | Varied timing |

## Skip

Most of AutoADHD's 12 agents serve a knowledge base, not the start of a task. Your design uses one loop in plain code with a few prompts, which Anthropic calls a workflow and recommends as the simpler choice ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)).

| Part | Why to skip it |
| --- | --- |
| The 12-agent team as a whole | The design says "few agents, not many". Each agent adds cost, logs, and failure points. |
| Implementer (self-healing) | It fixes script bugs that other agents find, as a silent tier 1 change ([Architecture.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Architecture.md#tier-1-silent-no-review-needed), [run-implementer.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/run-implementer.sh)). An LLM that changes the scheduler code without review breaks the deterministic core. |
| Extractor, Reviewer, and Retrospective | They turn voice memos into notes about people, events, beliefs, and places, and then check those notes ([Extractor.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Agents/Extractor.md)). Your inbox needs tasks, not a knowledge graph. A large knowledge base is also a risk of planning instead of doing. |
| Thinker and Mirror | Weekly agents that find patterns and "belief-action alignment" ([Mirror.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Agents/Mirror.md)). Mirror infers patterns about you, and the design prefers self-report. Look at this again only after the loop runs every day. |
| Researcher | Runs 3 perspective agents and a check pass for each task that needs research ([Researcher.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Agents/Researcher.md)). It is expensive and is a form of procrastivity. |
| Orchestrator | A state machine that runs a graph of task steps, about 900 lines of Python ([orchestrator.py](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/orchestrator.py)). It is too large for a one-week build, and the design shows one step at a time. |
| Codex runtime and handoff | The author paused it because it stalls under `launchd` ([agent-runtimes.conf](https://github.com/uetzel/AutoADHD/blob/main/Meta/agent-runtimes.conf)). |
| Email send through Gmail SMTP | The MVP gives the agent read-only email access. Drafts that you send yourself are enough. |
| Sprint board, vault MCP server, canvas builder, and approval email | Not in the MVP scope. The approval email script alone is 977 lines ([daily-approval-email.sh](https://github.com/uetzel/AutoADHD/blob/main/Meta/scripts/daily-approval-email.sh)). |

## What you must build yourself

AutoADHD stops at "surface the task". The steps after that are the core of your design, and they have no code to copy. Its README lists the "how did it go?" step as [planned, not built](https://github.com/uetzel/AutoADHD/blob/main/README.md#e-execution--learning-).

- **The "did you do it?" check-in.** A midday and an evening message that name one task and accept done, snooze, or not today.
- **The evening close.** Sorts leftovers into drop, tomorrow, or later, keeps "Now" at 3 items or fewer, and records why each task moved.
- **The learner.** Compares estimates with real durations, and logs if each cue led to a start or a finish.
- **Varied cue timing.** Random times in a window and cues at calendar transitions, instead of fixed `launchd` times. The decision rules follow the five parts of a just-in-time adaptive intervention.
- **Recovery mode and a pause switch.** The author lists both as missing: there is no "I'm overwhelmed" mode, and stale tasks become "a wall of shame" ([README.md](https://github.com/uetzel/AutoADHD/blob/main/README.md#whats-still-rough)).
- **One-tap energy check-in and calendar preview events.** AutoADHD has no energy input, and it treats calendar events as tier 3 creates, not proposals that you accept or reject.

## Sources

- [uetzel/AutoADHD](https://github.com/uetzel/AutoADHD), reviewed as of April 2026, MIT license. Key files: [README.md](https://github.com/uetzel/AutoADHD/blob/main/README.md), [Architecture.md](https://github.com/uetzel/AutoADHD/blob/main/Meta/Architecture.md), and [Meta/scripts](https://github.com/uetzel/AutoADHD/tree/main/Meta/scripts).
- [AI-powered ADHD systems: research findings](../research/ai-adhd-systems-findings.md), the source of the unified loop design and its principles.
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), Anthropic.
- [Claude Code settings and permissions](https://docs.anthropic.com/en/docs/claude-code/settings), Anthropic.
