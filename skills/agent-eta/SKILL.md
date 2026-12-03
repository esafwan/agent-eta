---
name: agent-eta
description: Give an honest time estimate (ETA) for agent-run work of any kind: code changes, refactors and test runs, presentations and documents, graphics and image generation, video renders, research, data pipelines, swarms of parallel agents. Use whenever asked "ETA?", "how long?", or before promising a finish time. Estimates from measured timings and the real critical path, never from how long a person would take.
---

# agent-eta: estimating agent work

Agent work is not human work. "That is about 35 minutes of work" is a human guess and does not apply. Elapsed time is set by model turns, tool latency, hard resource limits (CPU, API rate limits, concurrency caps, locks) and queue position. Always estimate from measurements.

## Procedure (do all steps, in order)

1. **Find the real state from timestamps, not memory.** Read start and end times from logs, task output, git history or file creation times: first and last timestamp of each agent or job. A file's last-write time is an end or heartbeat, never a start. Work out what is finished, what is running now, and since when.
2. **Name the critical path.** List the remaining steps. Mark each serial (one at a time because of a lock, a single machine, a dependency) or parallel. Parallel work costs the slowest item, not the sum. Respect caps: concurrent agents may be capped (for example `min(16, CPUs - 2)`, so 2 on a 4-CPU box); excess work queues.
3. **Price each remaining step from a measured baseline.** Use the table below or time a previous run of the same step in the same project. Scale by size (files, slides, scenes, seconds of video, test count).
4. **Add only real waits.** API rate limits and retries, a failed check followed by one fix-and-recheck loop, human approval gates, queue time behind another job.
5. **Answer with a clock time and a range**, and name the step most likely to slip. If a step is already done, say so; never include finished work in the total.
6. **Re-measure on every repeat of the question.** A second "ETA?" means redo step 1. Do not reuse the old number.

## Cost model by kind of work

| Kind | What actually sets the time |
|---|---|
| Code change | Reading and edits are fast (seconds per tool call); the cost is test/build/lint runs, CI queues and one expected fix loop. Time the project's test command once and reuse it. |
| Refactor across many files | Parallel agents cut it to the slowest file group, limited by the concurrency cap; add merge and verification. |
| Presentation or document | Drafting is quick; images, charts, rendering to file and a visual check dominate. |
| Graphics / image generation | API latency per image, rate limits, a visual check per image, regenerations (assume 10-20% redo). |
| Video | Voice-over per line (API bound), image sourcing (rate limits), and the render, which is CPU bound and serial per machine. |
| Research | Searches and page reads in parallel; cost is the slowest source plus synthesis. |
| Data pipeline | Download and compute time, which is measurable by sampling a small slice and scaling. |

## Measured baselines (video builds on a 4-CPU machine; add your own rows as you measure)

| Step | Measured |
|---|---|
| Opus planner writing a full plan (8 files, 18-19 scenes) | 8 min |
| Copy and adapt an existing pipeline into a new folder | 5 min |
| Voice-over, 48-50 lines, up to 3 takes each, with back-check | 25-35 min (API bound) |
| Photo lane, 10-12 images with licence lookup and visual check | 12-23 min (rate limits dominate) |
| Music, 4 generated parts joined, plus mix test | 4-5 min |
| Fact-check lane when the plan already has verdicts | under 1 min |
| Scene-building lane, 5-8 scenes | 10-14 min |
| Finish: sync, stills, review, render 19 scenes (6.5 min film), mix, assemble, commit | 26 min |
| Re-render 18 scenes and re-mix two languages | about 35 min |
| Whole pipeline, plan to final film, with only 2 agents at a time | about 96 min (a hand-sum said about 130) |

Non-video baselines are not measured yet. Time the first real run of a step and record it here before quoting numbers for it.

## Mistakes to avoid

- Treating a stage's last-write time as its start (this once produced "35-40 min" for a stage with 3 minutes left).
- Summing parallel lanes, or calling many lanes "parallel" when a cap or one CPU serialises them.
- Quoting human-effort numbers, or forgetting rate limits, renders and test suites.
- One bare number with no range, no clock time and no named risk.

## Output format

`ETA: ~HH:MM (range HH:MM-HH:MM). Now: <stage>, started HH:MM. Remaining critical path: <steps with measured minutes>. Likely slip: <step>.`
