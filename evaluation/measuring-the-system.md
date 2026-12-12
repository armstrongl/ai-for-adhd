# How to tell if the anti-ADHD system helps

December 10, 2026

## Summary

The system helps if you finish your one daily priority on more days with it than without it, and if that holds after the novelty wears off. This plan uses three measures that take one tap a day or come from the system's own log. It replaces a plain before-and-after comparison with two stronger checks:

- **Switch the system off and on.** A one-week baseline, two weeks with the system, one week with the system paused, then the system again. If the daily priority rate goes up, down, and up again with the switch, the system is the likely cause. This is a withdrawal design, a standard single-case method ([Kratochwill et al. 2010](https://ies.ed.gov/ncee/WWC/Docs/ReferenceResources/wwc_scd.pdf)).
- **Skip some cues at random.** At some decision points, the scheduler chooses "no cue" at random. You then compare how often you start a task after a cue and after no cue. This is a micro-randomized trial, the design built for just-in-time adaptive interventions ([Klasnja et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4732571)).

The background for these choices is in the [research findings doc](../research/ai-adhd-systems-findings.md), mainly the part on how the system learns.

## The three measures

Each measure must cost you almost no effort. In a trial of an ADHD medication-reminder app, only 16.7% of users kept logging ([PMC10377453](https://pmc.ncbi.nlm.nih.gov/articles/PMC10377453)). A measure that you stop recording on day four tells you nothing.

| Measure | What it answers | How you record it | When it exists |
| --- | --- | --- | --- |
| Daily priority done (main) | Did I do the one thing that mattered today? | Morning: name one task. Evening: tap done (1), partly (0.5), or not done (0) | Every phase, with or without the system |
| Cue to start | Do cues cause starts, or would I start anyway? | Automatic: the log shows a start or done event for the named task within 60 minutes of a decision point | Only while the system runs |
| Finished compared with moved | Does work get done, or only pushed to tomorrow? | Automatic: the evening close counts tasks finished and tasks moved | While the system runs. In the baseline, only if your task app records reschedules |

**Daily priority done** is the outcome that matters. It is the distal outcome, the long-term goal that the cues serve. Pick a task that you can finish in one day. If the task is too large, name its first finished piece. Record a missed evening tap as missing, not as "not done". You can fill it in the next morning, but not later.

**Cue to start** is the proximal outcome, the short-term effect that one cue is meant to cause ([Klasnja et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4732571)). Track one more number with it: the share of check-ins that you answer. A falling reply rate is the first sign of habituation or abandonment.

**Finished compared with moved** catches a failure that the other two miss: a full "Now" list where tasks roll forward each day. The findings doc lists this measure in the MVP for the one-week build.

## The baseline week and the phases

The test runs for five weeks in four phases. Each phase has at least five days, which is the minimum for a phase in a single-case design ([Kratochwill et al. 2010](https://ies.ed.gov/ncee/WWC/Docs/ReferenceResources/wwc_scd.pdf)).

| Phase | Length | System state | What you record |
| --- | --- | --- | --- |
| A1: baseline | 7 days | Off. No cues, briefs, or check-ins | Daily priority done only |
| B1: system | 14 days | On, with random no-cue points | All three measures |
| A2: pause | 7 days | Pause-all switch on. Only the morning and evening taps stay | Daily priority done only |
| B2: system again | 7 days or more | On | All three measures |

**What to do in the baseline week:**

1. Each morning, write the one task that matters most today. Use one fixed place, such as a single note on your phone or the capture bot with its scheduler off.
2. Each evening, record done, partly, or not done.
3. Do nothing else differently. Do not add new tools, timers, or plans during this week.

The morning and evening taps are a small intervention, because self-monitoring can change behavior by itself. That is acceptable. The test then measures what the system adds on top of self-monitoring, which is the question that matters for the build.

**If the baseline overlaps the one-week build:** Run it anyway, and mark it as an unusual week. Building the system changes your normal days, so the A1 numbers are less reliable. The A2 pause week protects the test, because it gives a second no-system phase at a normal time.

**Why B1 is two weeks:** New systems often last about three days ([Tildes discussion](https://tildes.net/~health.mental/1f6w/adhd_productivity_fundamentals)), and the first week can look good only because the system is new. Use the second week of B1 for the comparison.

## Cue compared with no cue

The random no-cue points show if a cue causes a start, or if you would start anyway. The scheduler already lists "no cue" as an intervention option, so this needs a few lines of code, not a new feature.

**How it works:**

1. At each decision point, the decision rules choose a task as usual.
2. Plain code then draws a random number. With a 70% chance, the system sends the cue. With a 30% chance, it sends nothing.
3. The log records the decision point in both cases: the time, the named task, cue or no cue, and your energy report if you gave one.
4. After 60 minutes, the system asks about the named task in the same way for cue and no-cue points. The answer records the actual start time, done, or not started.
5. The learner uses these answers to compare the two groups. A point with no answer is missing data, not a confirmed non-start.

The 70% value is a suggestion, not a value from research. A lower value gives a better comparison but less help. In the HeartSteps study, each of five daily decision points had a 40% chance of an activity suggestion, and the outcome was the step count in the next 60 minutes ([Klasnja et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4732571)).

**Rules for the random draw:**

- Never skip critical repeat-until-done items, such as medication or bills. These items always get a cue, so leave them out of the cue compared with no-cue comparison.
- Never tell yourself in advance which points are no-cue points.
- Keep the no-cue points in the log. Without them, the comparison is not possible.

**What to expect from the numbers:** With three decision points a day for three weeks of system use, you get about 60 points and about 18 no-cue points. That is enough to see a large difference, such as 60% compared with 25%. It is not enough to see a small one. A small difference is a reason to change the cues, not proof that they fail.

As a second use, you can split the same log by time of day or energy level. That shows when cues work for you, and it gives the weekly rule changes some data.

## Decision rule

Set the rule before you see any data, and do not change it after. The thresholds below are suggestions. Change them now if they do not fit you, then keep them fixed.

| Result | What the data shows | What to do |
| --- | --- | --- |
| Keep | Daily priority done is at least 1 more day a week in the second week of B1 than in A1. It falls in A2 and rises again in B2. Cue to start is clearly higher than no cue. The reply rate in the last system week is at least half of the first | Keep the system. Change rules once a week from the log |
| Change the cues | Daily priority done goes up, but cue to start is about the same as no cue | The morning brief or the evening close is the active part. Cut cues to fewer, better-timed ones |
| Change the timing | The reply rate falls by more than half from the first system week | Habituation. Change the timing windows and the wording before you add features |
| Stop | Daily priority done is not higher in B1 or B2 than in A1, or system upkeep takes more than your time budget | Stop building. Keep only the parts you used, such as capture |

**Set your upkeep budget now.** The findings doc warns that the build itself can become procrastivity. A budget such as 30 minutes a week after the build week is a reasonable start. You choose the value.

**If the rate stays high in A2:** This does not mean that the system failed. You may have learned the habit, so the effect carries over into the pause ([Kravitz and Duan 2014](https://www.aafp.org/content/dam/AAFP/documents/patient_care/nrn/design-implementation-n1-trials.pdf)). In that case, rely more on the cue compared with no-cue result.

## How to read the results

Read the results from one chart, not from statistics. Plot daily priority done for each day, with a vertical line at each phase change. Single-case researchers judge an effect by eye from six features of such a chart ([Kratochwill et al. 2010](https://ies.ed.gov/ncee/WWC/Docs/ReferenceResources/wwc_scd.pdf)):

- **Level:** Is the average higher in the system phases?
- **Trend:** Was the rate already going up before the system started?
- **Variability:** Do the days jump around so much that a change is hard to see?
- **Immediacy:** Does the rate change soon after each switch?
- **Overlap:** How many system days are better than the best baseline days?
- **Consistency:** Do both system phases look the same, and do both no-system phases look the same?

For cue to start, compare two percentages: starts after a cue and starts after no cue.

**Limits of this test:**

- It is a test of one person. It tells you if the system helps you. It does not tell you if it helps other people with ADHD.
- You know when the system is on, so expectation can change your results. Blinding is usually not possible for behavioral tools ([Kravitz and Duan 2014](https://www.aafp.org/content/dam/AAFP/documents/patient_care/nrn/design-implementation-n1-trials.pdf)). The random no-cue points are the part that expectation affects least.
- Workload, sleep, medication changes, and holidays change your weeks. Note unusual days in the log, and do not start a phase during a holiday.

## Sources

- [Klasnja, P., et al. (2015). Micro-randomized trials: An experimental design for developing just-in-time adaptive interventions. Health Psychology, 34, 1220–1228.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4732571) DOI: [10.1037/hea0000305](https://doi.org/10.1037/hea0000305)
- [Kratochwill, T. R., et al. (2010). Single-case design technical documentation. What Works Clearinghouse.](https://ies.ed.gov/ncee/WWC/Docs/ReferenceResources/wwc_scd.pdf)
- [Kravitz, R. L., and Duan, N. (Eds.) (2014). Design and implementation of N-of-1 trials: A user's guide. AHRQ.](https://www.aafp.org/content/dam/AAFP/documents/patient_care/nrn/design-implementation-n1-trials.pdf)
- [FOCUS medication-reminder app RCT (PMC10377453)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10377453)
- [Nahum-Shani, I., et al. Just-in-time adaptive interventions (PMC5364076)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5364076)
- [Tildes discussion, ADHD productivity fundamentals](https://tildes.net/~health.mental/1f6w/adhd_productivity_fundamentals)
- [AI-powered ADHD systems: research findings](../research/ai-adhd-systems-findings.md)
