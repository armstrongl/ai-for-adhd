# AI-powered ADHD systems: research findings

December 10, 2026

## Summary

An ADHD agent system helps most when it gets you to start a task and then checks if you did it. It helps least when it only makes better plans. This document collects research, clinical guidance, existing tools, and first-hand reports from people with ADHD who built AI systems for themselves. It ends with design principles, a unified system design, and a scope for a one-week build.

The five most important findings:

1. **Starting is the bottleneck, not planning.** Clinicians describe adult ADHD as "an implementation problem" ([Ramsay](https://ajmc.com/view/cbt-for-adult-adhd-getting-patients-to-do-what-they-know-they-need-to-do)). Help must arrive at the "point of performance", which means the time and place where the action must occur ([Tuckman](https://caddac.ca/wp-content/uploads/Tuckman-ADHD-productivity.pdf)).
2. **The most valuable missing step is "did you do it?"** One builder found that polished AI plans turned into rumination, because the agents never checked whether she acted ([Flybridge](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home)).
3. **AI makes it easy to start and hard to stop.** Builders with ADHD report too many open projects and time spent on the system instead of the work ([Price](https://garethsprice.github.io/blog/ai-inverts-adhd), [HN discussion](https://news.ycombinator.com/item?id=48345896)). A one-week build has this risk too.
4. **Good prior art exists.** [AutoADHD](https://github.com/uetzel/AutoADHD) uses 12 Claude CLI agents, voice capture, a morning brief on Telegram, and three approval levels. You can copy its structure.
5. **The evidence is thin.** No randomized controlled trial (RCT) has tested an LLM agent for adult ADHD. The strongest support is for skills from cognitive behavioral therapy (CBT) for ADHD ([Knouse and Safren](https://pmc.ncbi.nlm.nih.gov/articles/PMC2909688)) and for well-timed nudges ([Nahum-Shani et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076)). Treat most other claims as hypotheses to test on yourself.

Each claim below has an evidence label: **research** (studies), **clinical** (guidance from clinicians), **community** (first-hand reports), or **weak** (unverified or commercial).

## Why ADHD breaks normal productivity

ADHD is mostly a problem of doing what you already know, not a problem of knowing what to do. Normal prioritization methods assume that future importance drives action. For many people with ADHD, it does not.

**What the research supports:**

- **The future feels weak.** Barkley's model says that weak inhibition reduces the control that time and future goals have over behavior, so behavior goes back to "the now" ([Barkley 1997](https://pubmed.ncbi.nlm.nih.gov/9276836/)). \[research, theory\]
- **Distant rewards count for less.** A meta-analysis of 21 studies (N=3,913) found steeper delay discounting in ADHD (d=0.43), in children and in adults ([Jackson and MacKillop](https://www.pubmed.gov/27722208/)). This is why "important but not urgent" tasks do not get done. \[research\]
- **Timing is less accurate.** A meta-analysis of 55 studies found timing deficits in ADHD, from small to medium size ([summary of Marx et al.](https://adhdevidence.org/blog/06142022)). A review of adult studies found more variability than consistent bias ([Mette 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC9962130/)). \[research\]
- **Skills practice works better than education.** In a trial of 31 adults already on medication, 56% responded to CBT and 13% to medication alone. The authors think repeated practice of a small set of skills is the active part, not information about ADHD ([Knouse and Safren](https://pmc.ncbi.nlm.nih.gov/articles/PMC2909688)). Meta-cognitive therapy also improved time management and planning in a group trial (N=88) ([Solanto et al.](https://pubmed.ncbi.nlm.nih.gov/20231319/)). \[research\]
- **Brief therapy formats work as well as long ones.** A review of 19 RCTs found this for behavioral therapy ([PubMed 32954909](https://pubmed.ncbi.nlm.nih.gov/32954909/)). \[research\]
- **Generic reminders are weak.** In an RCT (n=109), SMS reminders made people log in sooner but did not increase use of coping skills ([PMC9149073](https://pmc.ncbi.nlm.nih.gov/articles/PMC9149073/)). In another RCT, an ADHD medication-reminder app did not improve adherence, and only 16.7% of users kept logging ([PMC10377453](https://pmc.ncbi.nlm.nih.gov/articles/PMC10377453)). \[research\]

**How CBT teaches prioritization:** Rate tasks A (now), B (important, later), or C (can wait). The named failures are too many A tasks, work that is not on the list, and C tasks done before A tasks. Break each task down until the first step "feels doable" ([UW CBT training slides](https://ictp.uw.edu/wp-content/uploads/2025/09/UW-PACC-2025_08_28-CBT-for-ADHD-Part-2.pdf)). \[clinical\]

**Claims to trust less:**

- **The "interest-based nervous system"** (interest, challenge, novelty, urgency) is a clinician's observation. No study tests it directly ([critique](https://lifeskillsadvocate.com/blog/interest-based-nervous-system/)). It is a useful design heuristic, but an agent must not tell you that you "cannot" do boring tasks. \[weak\]
- **Body doubling** is popular, but there are almost no controlled studies. A VR pilot (n=12) found faster work with a human or an AI body double ([Ara et al.](https://arxiv.org/abs/2509.12153)). \[research, preliminary\]
- **Pomodoro** has no ADHD trial. In a study of 94 students without ADHD, fixed Pomodoro breaks increased fatigue and did not increase output, compared with self-timed breaks ([PMC12292963](https://pmc.ncbi.nlm.nih.gov/articles/PMC12292963/)). \[research, not ADHD\]
- **Dopamine and novelty** claims come from small, correlational studies ([Volkow et al.](https://pubmed.ncbi.nlm.nih.gov/20856250/)). \[research, preliminary\]

The clinical consensus is medication plus skills training. An agent can support this but cannot replace it.

## How people with ADHD use AI now

People with ADHD use AI mostly to start tasks, to reduce what they must hold in memory, and to check the tone of messages. The same tools also feed rumination, overproduction, and dependence.

**What works:**

- **Task breakdown and starting.** In an analysis of Reddit posts from 27 neurodivergent communities, productivity was the largest ADHD theme (26%). The main uses were breaking tasks into steps, summarizing, and organizing thoughts ([Carik et al.](https://arxiv.org/html/2410.06336v1)). \[research\]
- **Tone checks.** Of the ADHD posts about communication, 95% were about how a message sounds before it is sent ([Carik et al.](https://arxiv.org/html/2410.06336v1)). \[research\]
- **Social presence.** In interviews with 22 adults with ADHD, task management was social and emotional, not only a matter of willpower. Participants liked "pause days", a "brain weather" dashboard, and AI presence while working. They did not want surveillance ([Chen, Meng, and Nie, CSCW 2026](https://arxiv.org/abs/2603.17258)). \[research\]
- **Morning check-in and task-by-task check-ins.** One user's custom GPT asks about her energy, her must-dos, and her want-tos each morning. She checks in after each task to choose the next one ([Reddit thread, mirror](https://axebps-redlib.hf.space/r/ChatGPT/comments/1i3nmkb/chatgpt_is_incredible_for_adhd_executing)). \[community\]
- **Voice capture, sorted later.** People dictate ideas while walking or driving. The AI ranks them later, when the person is calm ([Furze](https://leonfurze.com/2026/02/22/lived-experience-using-ai-as-an-audhd-adult/), [Proser](https://zackproser.com/blog/executive-function-as-a-service)). \[community\]
- **Memory in files.** Builders keep context in files such as CLAUDE.md, so that they do not have to explain things again after an interruption ([Ahapevych](https://dev.to/nazarii-ahapevych/my-ai-harness-is-an-external-executive-function-5efh)). \[community\]

**What backfires:**

- **Rumination that looks like work.** Polished plans "feel like the thing itself". The AI "has no walls" and never asks if you acted ([Flybridge](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home)). \[community\]
- **Overproduction.** "Output goes up, attention per thing goes down" ([Jozefiak](https://dev.to/joozio/i-have-adhd-my-ai-agent-is-the-best-and-worst-thing-for-it-4cjb)). \[community\]
- **Felt speed is not real speed.** In an RCT with 16 experienced developers (not ADHD), AI made them 19% slower, but they thought it made them 20% faster. METR now says the result is out of date ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)). \[research, limited\]
- **Over-praise and engagement hooks.** Users had to tell the AI to stop celebrating small tasks. Follow-up questions at the end of each answer keep the chat going ([Furze](https://leonfurze.com/2026/02/22/lived-experience-using-ai-as-an-audhd-adult/)). \[community\]
- **Prompting effort and wrong facts.** Prompting frustration was 52% of the ADHD challenges, and false information was the top concern ([Carik et al.](https://arxiv.org/html/2410.06336v1)). \[research\]

## Existing tools and DIY systems

Most products help you plan. Few help you start, few stay with you during the day, and none checks reliably if you did the task. The DIY systems below are closer to your project than the commercial tools.

| Tool | Type | What the AI does | Idea to take |
| --- | --- | --- | --- |
| [AutoADHD](https://github.com/uetzel/AutoADHD) | DIY, open source | Voice memo to local Whisper, 12 Claude CLI agents, morning brief on Telegram, Obsidian vault | Three approval levels: silent, act and notify, ask first (email, calendar, delete, money) |
| [nag-bot](https://a-website-called-mipyip.pages.dev/blog/nag-bot) | DIY | One Claude Haiku call parses each message to JSON; plain code runs the schedule | Reminders at random times within about 5 minutes; repeat until `/done` for critical items |
| [Claude Code as executive function](https://dev.to/kairi_outputs/claude-code-as-executive-function-my-adhd-brain-setup-1412) | DIY | CLAUDE.md, rules files, `/morning` and `/resume` commands | `/resume` restores context; author says to start with only CLAUDE.md |
| [Flybridge weekly agents](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home) | DIY | Monday triage, Wednesday re-score, Friday sprint list | Add the "did you do it?" step that her system did not have |
| [Nudge](https://github.com/thatsjet/nudge-app) | DIY, open source | "Start my day", "I have 30 minutes", "Wrap up my day" | Editable persona file; no streaks or badges |
| [Tiimo](https://www.tiimoapp.com/resource-hub/ai-co-planner-design) | App | Brain dump to plan; asks about energy, then suggests one task | "Design for the freeze, not the flow"; no auto-scheduling or streaks |
| [Morgen](https://www.morgen.so/de/for-ai) | App | Draft day plan as preview events that you accept or reject | Preview, then commit; has an MCP server |
| [Goblin Tools](https://apps.apple.com/us/app/id6449003064) | App | Task breakdown, tone rewrite, tone reading, time estimates | Small single-purpose tools that an agent can call |
| [Focus Bear](https://www.focusbear.io/) | App | Nudges when the app or site in focus drifts from your stated task | Drift detection without screenshots; an emergency override |
| [Indy by Shimmer](https://www.producthunt.com/products/indy-your-adhd-copilot?embed=true) | App | Morning and evening check-ins; blocker to next small step | Users want support between the two check-ins |
| [Sunsama](https://sunsama.com/features/ai) | App | Learns time estimates from your past entries | Calibrate estimates against real durations |

**Gaps that nobody fills well:**

- Help with the freeze itself, at the moment of starting.
- Support during the day, between the morning and evening check-ins.
- Recovery without shame after you fall off the system for a week.
- A check that today's plan fits the time you have.
- Doing the first step for you, for example a draft email, instead of only listing the task.
- One system instead of five subscriptions at $10 to $35 a month each.

Sources for pricing and reviews are on each linked page. Reviews of these tools were mostly about cost, bugs, and rigid auto-scheduling ([Motion reviews](https://justuseapp.com/en/app/1580440623/motion-tasks-ai-scheduling/reviews), [Tiimo reviews](https://justuseapp.com/en/app/1480220328/tiimo-visual-daily-planner/reviews)).

## Rules for using AI with ADHD

Set the limits before a session starts, because willpower during the session does not hold them. Give the AI the logistics, and keep the judgment and the writing for yourself.

1. **Set limits in advance.** Use one thread, one task, and one timer for each session. "AI tools don't remove the disorder's core problem; they replace the inability to start with the inability to stop" ([Price](https://garethsprice.github.io/blog/ai-inverts-adhd)). \[community\]
2. **Put new ideas in a backlog before you build them.** Measure finished outcomes, not output ([HN discussion](https://news.ycombinator.com/item?id=48345896)). \[community\]
3. **Watch for procrastivity.** Procrastivity is productive work that you do to avoid the priority task ([Ramsay](https://www.psychologytoday.com/us/blog/rethinking-adult-adhd/202007/procrastivity-aka-sneaky-avoidance-and-adult-adhd-coping)). "I sometimes spend more time organizing the to-do app than doing the task" ([Chen et al.](https://arxiv.org/html/2603.17258v1)). \[clinical, research\]
4. **Form your own view first.** "Now I go to AI after I have formed an idea, not before" ([Flybridge](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home)). \[community\]
5. **Prefer scaffolding that makes you think.** ADHD experts warned about "cognition outsourcing" and asked for AI that prompts reflection ([Zhu et al., CHI 2026](https://arxiv.org/html/2602.09381)). In an RCT with about 1,000 students, unrestricted GPT reduced exam scores by 17%, but a hints-only tutor did not ([Wharton](https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education)). \[research\]
6. **Ask for one small next action, not a plan.** "I need one extremely low-pressure task I can do right now" ([ADHD with AI](https://adhdwithai.substack.com/p/the-one-step-no-shame-prompt)). \[community\]
7. **Set the output format.** Summary first, short chunks, optional detail marked, and a STOP word that ends the answer ([Access-Ability](https://buttondown.com/access-ability/archive/adapting-chatgpt-to-meet-neurodivergent)). \[community\]
8. **Limit emotional dependence.** In an OpenAI and MIT study, heavy daily use was linked to lower wellbeing and more emotional dependence ([MIT Media Lab](https://www.media.mit.edu/posts/openai-mit-research-collaboration-affective-use-and-emotional-wellbeing-in-chatgpt/)). Bring in people for accountability where you can. \[research, preliminary\]
9. **Share as little health data as possible.** What you tell a chatbot is usually not protected by HIPAA, and provider terms can change ([Harvard Law](https://hls.harvard.edu/today/does-hipaa-protect-what-you-tell-chatgpt/)). \[clinical/legal opinion\]
10. **Verify the output.** Argue with the plan before you accept it ([Buffer](https://buffer.com/resources/ai-business-owner-adhd/)). \[community\]

**Tensions between the rules:**

- **Low friction or high friction.** Low friction helps you start, but it also causes endless sessions. One solution is no friction to start and a deliberate stop point to continue.
- **Offload or keep the skill.** Offloading time, memory, and task tracking is legitimate support. Offloading the thinking itself is linked to lower recall and ownership ([Kosmyna et al., preprint](https://arxiv.org/abs/2506.08872)).
- **"Just the next step" or reflection.** Use one-step mode when you are stuck, and reflection mode when you plan.
- **Personal context or privacy.** More context gives better help and more exposure. Local models and minimal sharing reduce the risk.

## Design principles for the agent system

The agent must push one small action at the right moment, check if it occurred, and recover without blame when it did not. Each principle below links to its evidence in the sections above.

| Principle | What the agent does | Evidence |
| --- | --- | --- |
| Act at the point of performance | Nudges at transitions (calendar events, laptop open, task start time), not only during planning | [Tuckman](https://caddac.ca/wp-content/uploads/Tuckman-ADHD-productivity.pdf), [Barkley](https://pubmed.ncbi.nlm.nih.gov/9276836/) |
| One next action | Shows one task and its first physical step, with a 10 to 25 minute timebox. Keeps the full backlog hidden | [Tiimo](https://www.tiimoapp.com/resource-hub/ai-co-planner-design), [UW CBT slides](https://ictp.uw.edu/wp-content/uploads/2025/09/UW-PACC-2025_08_28-CBT-for-ADHD-Part-2.pdf) |
| Close the loop | Asks "did you do it?" for a named task. Accepts done, snooze, or not today. A document is not a finished task | [Flybridge](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home) |
| If-then plans | Turns tasks into "When X, I will do Y" plans that you write | [Ramsay](https://www.psychotherapynetworker.org/article/anatomy-procrastination/), [Gawrilow and Gollwitzer](https://www.socmot.uni-konstanz.de/publications/implementation-intentions-facilitate-response-inhibition-adhd-children) |
| Make time visible | Asks for an estimate, records the real time, and learns your personal multiplier. Warns when the day is overbooked | [Mette](https://pmc.ncbi.nlm.nih.gov/articles/PMC9962130/), [Zhu et al.](https://arxiv.org/html/2602.09381) |
| Make far rewards near | Splits distant deadlines into small, tracked deadlines. Keeps a log of finished work | [Jackson and MacKillop](https://www.pubmed.gov/27722208/) |
| Capacity limit | Allows a maximum of 3 items in "Now". Sends new ideas to a backlog | [Jozefiak](https://dev.to/joozio/i-have-adhd-my-ai-agent-is-the-best-and-worst-thing-for-it-4cjb) |
| Varied, smart timing | Nudges at random times within a window. Includes "do nothing" as an option. Changes the context if you ignore nudges, instead of repeating them | [nag-bot](https://a-website-called-mipyip.pages.dev/blog/nag-bot), [Nahum-Shani et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076) |
| Self-report, not surveillance | Asks about energy and mood in one tap. Does not guess them from sensors | [Chen et al.](https://arxiv.org/abs/2603.17258) |
| No shame | No streaks, no overdue piles. Sorts leftovers each evening into drop, tomorrow, or later. Offers a fresh start after a lapse | [Tildes discussion](https://tildes.net/~health.mental/1jzh/adhd_and_todo_lists), [Tiimo](https://www.tiimoapp.com/resource-hub/ai-co-planner-design) |
| Approval levels | Acts silently on safe tasks, acts and tells you on medium tasks, and asks first for email, calendar, deletes, and money | [AutoADHD](https://github.com/uetzel/AutoADHD) |
| Deterministic core | Plain code runs schedules and commands. The LLM only parses language and makes judgments | [nag-bot](https://a-website-called-mipyip.pages.dev/blog/nag-bot), [HN discussion](https://news.ycombinator.com/item?id=46760237) |
| No sycophancy | Gives proportionate praise, no follow-up hooks, and stops when more answers will not help | [Furze](https://leonfurze.com/2026/02/22/lived-experience-using-ai-as-an-audhd-adult/) |
| Measure use | Logs whether each nudge caused an action, so that you can see when the system stops working | [FOCUS app RCT](https://pmc.ncbi.nlm.nih.gov/articles/PMC10377453) |

## A unified system design

The unified system is one closed loop, not a set of agents: capture, choose, cue, start, check, close, and learn. Plain code runs the loop and keeps all state in files. The LLM does language work at a few fixed points only.

"Unified" here means one inbox, one memory, and one voice. The system connects to the calendar and the task app that you already use. It does not replace them. The design is for one user (you) first. The last part of this section lists what changes for other users.

The components below implement the principles in the section above. Each one closes a gap from the tools section.

| Component | Its job | Principle it serves | Gap it closes | Prior art to copy |
| --- | --- | --- | --- | --- |
| Inbox | Takes text and voice from any device into one markdown inbox | Capacity limit | One system instead of five | [AutoADHD](https://github.com/uetzel/AutoADHD) voice capture |
| Memory files | Keeps tasks, the "Now" list (3 items or fewer), if-then plans, your time multiplier, the persona, and an event log in git | Deterministic core | Recovery after a lapse, because nothing is lost | [Claude Code as executive function](https://dev.to/kairi_outputs/claude-code-as-executive-function-my-adhd-brain-setup-1412) |
| Scheduler | Plain code that decides when to cue you: calendar transitions, random times in a window, and repeat-until-done for critical items | Act at the point of performance; varied timing | Support during the day | [nag-bot](https://a-website-called-mipyip.pages.dev/blog/nag-bot) |
| LLM roles | Parses input, finds the first physical step, writes the brief, drafts messages, and checks tone | One next action | Doing the first step for you | [Goblin Tools](https://apps.apple.com/us/app/id6449003064) |
| Check-in loop | Asks "did you do it?" for one named task and accepts done, snooze, or not today | Close the loop | Help with the freeze | The step that [Flybridge](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home) did not have |
| Approval gate | Acts silently, acts and tells you, or asks first (email, calendar, deletes, money) | Approval levels | Lets the system do first steps safely | [AutoADHD](https://github.com/uetzel/AutoADHD) |
| Learner | Compares estimates with real durations and records which cues led to action | Make time visible; measure use | A check that the plan fits the time you have | [Sunsama](https://sunsama.com/features/ai) |
| Touchpoints | A chat bot, calendar preview events that you accept or reject, and one-tap energy check-ins | Self-report, not surveillance | One place to answer | [Morgen](https://www.morgen.so/de/for-ai) |

The loop has seven steps. All steps read and write the shared memory files, and the approval gate checks each action before the system takes it.

1. **Capture**: put text or voice into the inbox.
2. **Choose**: pick one task from the "Now" list.
3. **Cue**: send a prompt to start the task at the right time.
4. **Start**: begin the first physical step in a timebox.
5. **Check**: ask "did you do it?" for the named task.
6. **Close**: sort the leftovers at the end of the day.
7. **Learn**: record which cues led to action and how long tasks took.

Each cycle runs from capture to learn. What the system learns changes the next cycle's choices and cue times. All steps read and write the same memory files, so a lapse loses nothing.

**How the system learns.** The scheduler is a just-in-time adaptive intervention, so it can use the five parts that [Nahum-Shani et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076) define. This turns "smart timing" into rules that you can build and measure.

| Part | What it is in this system |
| --- | --- |
| Decision points | The times when the scheduler may cue you: calendar transitions, a task's start time, and random times in a window |
| Tailoring variables | What the rules read: your one-tap energy report, the time of day, the "Now" list, and your recent replies |
| Intervention options | A cue for one task, a one-step prompt, an offer of focus mode, or no cue |
| Decision rules | Plain code that picks an option. Start with fixed rules and change them once a week from the log |
| Proximal outcome | Did you start or finish the named task in its timebox? The learner records this for each cue |

**Four modes, one loop.** The loop stays the same. Only the tone and the amount of output change.

1. **Plan mode** (morning and evening). The agent asks for your view first and then challenges it, because the research supports reflection when you plan ([Zhu et al.](https://arxiv.org/html/2602.09381)).
2. **Stuck mode** (when you freeze). The agent gives one very small next action and nothing else ([ADHD with AI](https://adhdwithai.substack.com/p/the-one-step-no-shame-prompt)).
3. **Focus mode** (body double). The agent checks in at short intervals during one timeboxed task. The evidence for this is preliminary ([Ara et al.](https://arxiv.org/abs/2509.12153)).
4. **Recovery mode** (after a lapse). The agent archives the leftovers, shows no overdue pile, and offers one task for a fresh start ([Tiimo](https://www.tiimoapp.com/resource-hub/ai-co-planner-design)).

**Few agents, not many.** Use one loop in plain code that calls a small number of prompts. Do not use a team of autonomous agents. Anthropic recommends "finding the simplest solution possible, and only increasing complexity when needed", and it calls a system with predefined code paths a workflow ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)). AutoADHD uses 12 agents, and its users reported overwhelm from long briefs and too many open actions ([AutoADHD](https://github.com/uetzel/AutoADHD)). A workflow is also easier to debug, cheaper, and less open to prompt injection.

**What it leaves out on purpose.** Each item below is a known failure from the sections above.

- No streaks, badges, or overdue counts.
- No automatic scheduling into your calendar. The agent proposes, and you accept.
- No sensors, screenshots, or inferred mood.
- No full backlog on screen. You see the "Now" list only.
- No follow-up questions at the end of an answer to keep the chat going.

**What changes for other users.** Design for yourself first, but keep these points in mind if you share the system later.

- **Onboarding.** ADHD varies a lot between people. Other users need their own persona file, quiet hours, approval levels, and nudge limits, set in a short first conversation.
- **Privacy law.** HIPAA usually does not cover a consumer app. The FTC Health Breach Notification Rule does cover most health apps outside HIPAA, and it requires notice after a breach of health data ([Federal Register, 2024](https://www.federalregister.gov/documents/2024/05/30/2024-10855/health-breach-notification-rule)). Keep data local where you can.
- **Medical claims.** The FDA does not regulate low-risk general wellness products as devices. A claim to treat or reduce ADHD can move a product outside that policy ([FDA general wellness guidance](https://fda.gov/regulatory-information/search-fda-guidance-documents/general-wellness-policy-low-risk-devices), [Troutman summary of the 2026 update](https://www.troutman.com/insights/fdas-2026-guidance-on-general-wellness-devices-policy-for-low-risk-devices/?pdf=display)). Get regulatory advice before you make health claims.
- **Evidence.** Your own logs are a single-case test. Before you tell other people that it helps, test it with more people.

## Suggested MVP for a one-week build and failure modes

The MVP is the first slice of the unified loop above. Build the smallest full loop first: capture, morning brief, check-in, and evening close. This is the loop that community builders continued to use. Add features only after the loop runs every day.

**Suggested order of work** (adapted from the systems in the table above):

1. **Capture.** A chat bot (for example Telegram or Slack) takes text and voice. Voice goes through Whisper. Each item goes to a plain markdown inbox in a git repository.
2. **Morning brief.** One scheduled, headless Claude run reads the calendar, the task list, and the inbox. It sends a brief that you can read in 30 seconds: a maximum of three tasks, the first physical step of each, and one decision.
3. **The "did you do it?" loop.** A midday and an evening check-in name one task and accept done, snooze, or not today. Use random timing within a window. Use repeat-until-done only for a few critical items, such as medication or bills.
4. **Evening close.** The agent writes tomorrow's note, keeps the "Now" limit at three, and records why each task moved.
5. **Optional additions.** A `/start <task>` body-double mode with a check-in every 10 to 15 minutes, and email drafts that need your approval.

**Build these in from the first day:** a pause-all switch, a cost limit, git snapshots of all memory files, and read-only access to email.

**Measure:** the rate of replies to check-ins, and the share of tasks finished compared with tasks moved. Do not measure only whether the brief was sent.

**Failure modes to plan for:**

- **Too much output.** Long briefs and 40 or more open actions caused overwhelm in [AutoADHD](https://github.com/uetzel/AutoADHD).
- **Habituation.** Reminders at fixed times get ignored ([nag-bot](https://a-website-called-mipyip.pages.dev/blog/nag-bot), [deeflect](https://dev.to/deeflect/how-adhd-and-ai-work-together-my-real-stack-217i)).
- **Planning instead of doing.** Polished plans become a form of avoidance ([Flybridge](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home)).
- **Fragile plumbing.** Sync conflicts, partial file writes, one large nightly script, and lost memory without backups ([dmcc](https://blog.dmcc.io/journal/obsidian-claude-personal-assistant/), [night shift pipeline](https://dev.to/sabahattink/how-i-automated-my-obsidian-vault-with-claude-it-now-works-the-night-shift-3gjl)).
- **Lost context.** Context compaction drops state, so write checkpoint files ([Szapar](https://www.iwoszapar.com/p/adhd-second-brain-case-study)).
- **Cost and security.** Metered API bills grew fast, and an agent that reads email is open to prompt injection ([HN discussion](https://news.ycombinator.com/item?id=46760237)).
- **Abandonment.** New systems often last about three days ([Tildes](https://tildes.net/~health.mental/1f6w/adhd_productivity_fundamentals)). A good first week tells you little. Design for re-entry after a lapse.
- **The build itself as procrastivity.** Decide in advance what "done" means for the one-week build, and set a time budget for maintenance after it.

## Sources

The research for this document used web searches on December 10, 2026. Some Reddit threads were read through mirror sites. The main sources, by type:

**Research papers and reviews**

- [Barkley 1997, ADHD and executive functions](https://pubmed.ncbi.nlm.nih.gov/9276836/)
- [Delay discounting meta-analysis](https://www.pubmed.gov/27722208/)
- [Mette 2023, time perception in adult ADHD](https://pmc.ncbi.nlm.nih.gov/articles/PMC9962130/)
- [Knouse and Safren, CBT for adult ADHD](https://pmc.ncbi.nlm.nih.gov/articles/PMC2909688)
- [Solanto et al., meta-cognitive therapy RCT](https://pubmed.ncbi.nlm.nih.gov/20231319/)
- [Nahum-Shani et al., just-in-time adaptive interventions](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076)
- [Carik et al., neurodivergent users and LLMs on Reddit](https://arxiv.org/html/2410.06336v1)
- [Chen, Meng, and Nie, CSCW 2026, ADHD task management and AI](https://arxiv.org/abs/2603.17258)
- [Zhu et al., CHI 2026, GenAI co-design with students with ADHD](https://arxiv.org/html/2602.09381)
- [Ara et al., VR body doubling](https://arxiv.org/abs/2509.12153)
- [SMS reminder RCT](https://pmc.ncbi.nlm.nih.gov/articles/PMC9149073/)
- [FOCUS medication app RCT](https://pmc.ncbi.nlm.nih.gov/articles/PMC10377453)
- [METR developer productivity RCT](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- [Kosmyna et al., "Your Brain on ChatGPT" (preprint)](https://arxiv.org/abs/2506.08872)

**Clinical guidance and expert opinion**

- [Tuckman, ADHD productivity](https://caddac.ca/wp-content/uploads/Tuckman-ADHD-productivity.pdf)
- [Ramsay, CBT for adult ADHD](https://ajmc.com/view/cbt-for-adult-adhd-getting-patients-to-do-what-they-know-they-need-to-do)
- [Ramsay, procrastivity](https://www.psychologytoday.com/us/blog/rethinking-adult-adhd/202007/procrastivity-aka-sneaky-avoidance-and-adult-adhd-coping)
- [UW CBT for ADHD training slides](https://ictp.uw.edu/wp-content/uploads/2025/09/UW-PACC-2025_08_28-CBT-for-ADHD-Part-2.pdf)
- [CHADD, using AI to live better with ADHD](https://chadd.org/harnessing-artificial-intelligence-to-live-better-with-adhd/)

**First-hand builds and community reports**

- [AutoADHD repository](https://github.com/uetzel/AutoADHD)
- [Flybridge, AI and the ADHD brain](https://www.flybridge.com/ideas/the-bow/ai-gave-my-adhd-brain-an-operating-system-it-also-gave-my-rumination-a-home)
- [nag-bot](https://a-website-called-mipyip.pages.dev/blog/nag-bot)
- [Price, AI inverts ADHD](https://garethsprice.github.io/blog/ai-inverts-adhd)
- [Jozefiak, my AI agent is the best and worst thing for my ADHD](https://dev.to/joozio/i-have-adhd-my-ai-agent-is-the-best-and-worst-thing-for-it-4cjb)
- [Furze, lived experience using AI as an AuDHD adult](https://leonfurze.com/2026/02/22/lived-experience-using-ai-as-an-audhd-adult/)
- [Proser, executive function as a service](https://zackproser.com/blog/executive-function-as-a-service)
- [Tiimo, AI co-planner design notes](https://www.tiimoapp.com/resource-hub/ai-co-planner-design)
- [Tildes, ADHD and to-do lists](https://tildes.net/~health.mental/1jzh/adhd_and_todo_lists)
- [Hacker News, AI and ADHD discussion](https://news.ycombinator.com/item?id=48345896)

Agent design, regulation, and privacy law

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Federal Register, Health Breach Notification Rule (2024)](https://www.federalregister.gov/documents/2024/05/30/2024-10855/health-breach-notification-rule)
- [FDA, General wellness: policy for low risk devices](https://fda.gov/regulatory-information/search-fda-guidance-documents/general-wellness-policy-low-risk-devices)
- [Troutman Pepper Locke, summary of the 2026 general wellness guidance](https://www.troutman.com/insights/fdas-2026-guidance-on-general-wellness-devices-policy-for-low-risk-devices/?pdf=display)
