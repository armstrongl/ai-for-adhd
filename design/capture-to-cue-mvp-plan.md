# Capture-to-cue loop: MVP plan for a one-week build

December 10, 2026

The MVP for the one-week build is one small loop that runs every day: you capture to one inbox, pick one task from a maximum of three, get a cue to start it, and answer a "did you start?" check.

## Scope

The MVP builds four steps of the seven-step loop in the [findings doc](../research/ai-adhd-systems-findings.md): capture, choose, cue, and check. The "did you start?" check is in scope because a cue without a check cannot learn, and it is the step that the Flybridge system did not have.

- **In scope**: text capture to one inbox, a morning brief with a maximum of 3 tasks, one chosen task, a start cue with its first physical step, and a check after the timebox.
- **Later, if time permits**: evening close, voice capture through Whisper, body-double mode, and email drafts.
- **Out of scope on purpose**: streaks, overdue counts, automatic calendar writes, sensors, and a full backlog view.

## Tech choices

Each choice uses the simplest option that keeps cues reliable and costs predictable.

| Area | Choice | Reason |
| --- | --- | --- |
| Language | Python | Small, readable, and good bot and scheduler libraries |
| Chat channel | [Telegram bot](https://core.telegram.org/bots/api) | Simple API, inline buttons, and voice notes for later |
| Host | A small always-on server | A sleeping laptop misses cues. A Mac with launchd is the fallback |
| Task source of truth | Markdown files in the repo | One inbox and one memory, with no sync to a second task app during the one-week build |
| Calendar | Google Calendar, read-only | Finds gaps for cues. The agent never writes to it |
| LLM | Direct Claude API calls with a hard monthly cap | Haiku 5.5 parses items. Sonnet 5.5 writes the brief. Easier to cap than a subscription run |
| State | Markdown and JSONL files in git | A commit after each write, so a lapse or a bad write loses nothing |

## Architecture

The system is one small Python service with one loop in plain code, not a team of agents. This follows the advice in [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) to use the simplest solution that works.

1. **Bot**: receives your messages and sends cues with three buttons: start, snooze, and not today.
2. **Memory files**: `inbox.md`, `tasks.md`, `now.md` (3 items or fewer), and `events.jsonl`, all in one git repo.
3. **Scheduler**: plain code that picks the cue time. It uses your chosen start time, a gap in the calendar, or a random time in a window.
4. **LLM calls**: three fixed points only. It parses an inbox item into a task, finds the first physical step, and writes the morning brief.
5. **Safety from day one**: a pause-all command, a daily cost cap, and a git commit after each write.

All parts read and write the same files, so each step can fail or restart without losing state.

## Day plan

Each day adds one step of the loop, so a working loop exists at the end of each day.

1. **Day 1, capture**: set up the repo, the file layout, and the bot. Text messages go to `inbox.md`.
2. **Day 2, choose**: the LLM parses inbox items into tasks. The morning brief offers 3 tasks, and you tap one.
3. **Day 3, cue**: the scheduler sends the start cue with the first physical step and logs your reply.
4. **Day 4, check**: the bot asks "did you start?" after the timebox and records started, snooze, or not today. A second question asks if the task is done. The log keeps started and done as separate events.
5. **Day 5, use it**: you run it for a full day, fix the bugs, and read the log.

## Done and measures

The one-week build is done when the loop sends you a cue each day for 5 days after the build week and you reply to it. A sent brief alone does not count.

- **Reply rate**: the share of cues and checks that you answer.
- **Start rate**: the share of cues that lead to a started task in its timebox.
- **Moved versus finished**: the share of tasks finished compared with tasks moved.

Set a maintenance budget after the build week so that the build does not become the procrastination.

## Open questions

- [ ] Which server runs the service: a VPS, a home machine, or a Mac as a fallback?
- [ ] Which calendar holds the real schedule?

## Sources

- [AI-powered ADHD systems: research findings](../research/ai-adhd-systems-findings.md), sections "A unified system design" and "Suggested MVP for a one-week build"
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), Anthropic
- [Telegram Bot API](https://core.telegram.org/bots/api)
