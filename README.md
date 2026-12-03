# agent-eta

Honest time estimates for work done by AI agents.

People guess "about 35 minutes of work". Agents do not work like that. Their elapsed time comes from model turns, tool latency, CPU and API limits, concurrency caps and queue position. `agent-eta` is a skill that makes an agent estimate from **measurements and the real critical path** instead of intuition, and answer in a form you can plan around.

Works for code changes, refactors, presentations and documents, graphics and image generation, video builds, research, data pipelines and swarms of parallel agents.

## What you get

A reply like this, every time and again on every re-ask:

```
ETA: ~19:35 (range 19:30-19:45). Now: render, started 19:06.
Remaining critical path: render 19 scenes (serial, ~15 min) -> mix and assemble (~3 min).
Likely slip: render, if another job holds the render lock.
```

## How it estimates

1. **Read the real state from timestamps**, not memory: first and last timestamp of each agent or job. A file's last-write time is never a start time.
2. **Find the critical path.** Serial steps add up; parallel steps cost the slowest one. Respect caps such as `min(16, CPUs - 2)` concurrent agents.
3. **Price each remaining step from a measured baseline**, scaled by size.
4. **Add only real waits:** rate limits, retries, one fix-and-recheck loop, approval gates, queues.
5. **Answer with a clock time, a range and the step most likely to slip.**
6. **Re-measure on every repeat** of the question.

The skill also carries a cost model per kind of work (code, documents, graphics, video, research, data) and a table of measured baselines you extend as you time more steps.

## Install

Copy the skill folder into your agent's skills directory:

```bash
git clone https://github.com/esafwan/agent-eta
cp -r agent-eta/skills/agent-eta <your-skills-directory>/
```

Or place `skills/agent-eta/SKILL.md` in a project's own skills folder so it is shared with everyone who works on that project.

## Use

Ask for an ETA in any way ("ETA?", "how long will this take?", "when will it be done?"), or have an agent consult the skill before it promises a finish time.

## Measured baselines

Real numbers from a multi-agent video build on a 4-CPU machine: a plan-to-final-film pipeline took about 96 minutes with only 2 agents running at a time, against about 130 minutes if you simply added up each lane. The full table is in [`skills/agent-eta/SKILL.md`](skills/agent-eta/SKILL.md). Non-video baselines are not measured yet; time your first real run of a step and add a row.

## Contributing

Add measured rows (step, size, minutes, what limited it) for your own kinds of work. Keep estimates grounded in logs, not guesses.
