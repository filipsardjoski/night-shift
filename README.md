# night-shift

A Claude Code skill for long, unattended builds: you approve a plan in the evening, Claude builds
the whole milestone while you're away, and in the morning there is a branch, a handover and a log
of everything that happened.

It is less about prompting and more about structure. Nothing important lives only in the chat:
the rules, the plan, the history and the open questions are files in your repository, so any fresh
session can pick up where the last one stopped, and you can review every decision afterwards.

## What it gives you

- **A milestone plan format**: goal, numbered decisions (`D1`, `D2`, …), steps with exact files and
  a check each, waves for parallel work, who does each step, what only you can do, a gate, and a
  handover.
- **A run loop**: build, check, commit, log, per step, on its own branch and worktree.
- **Cautious defaults instead of stopping**: when the run is unsure it takes the conservative
  reading, writes the question down, and keeps going, so you don't wake up to a session stuck on
  question one.
- **Cheaper models for the simple work**: steps with a complete brief and a mechanical check go to a
  mid-size or small model; design, money, security and migrations stay on the strongest one.
- **Safety valves**: delegates escalate instead of guessing, no agent reviews its own work, the
  review loop is bounded, and the run stops at the gate.
- **Traceability**: commit trailers (`Agent-Run`, `Agent`, `Model`, `Step`) record which model wrote
  what, in git itself.
- **No model turns spent waiting on CI**: checks are watched by a background command.

## The files it keeps in your repo

| File | What it holds |
|---|---|
| `CLAUDE.md` | Rules that never change |
| `plan/00_master_plan.md` | The map and a dated status line |
| `plan/M<n>_<name>.md` | One milestone: decisions, steps, waves, gate, session prompt, handover |
| `docs/RUNLOG.md` | One line per event: the memory between sessions |
| `docs/questions-for-<party>.md` | What the run could not settle, instead of stopping |
| `docs/manual-checks.md` | What only a human can do |

## Install

Personal (all projects):

```bash
git clone https://github.com/filipsardjoski/night-shift.git
cp -r night-shift/skills/night-shift ~/.claude/skills/
```

One project:

```bash
cp -r night-shift/skills/night-shift <your-repo>/.claude/skills/
```

## Use

1. Ask Claude Code to plan a milestone with night-shift. Read the plan, answer its decisions.
2. Paste the plan's session prompt into a new session and leave.
3. In the morning, read the Handover and the RUNLOG, run the gate checks that need you, merge.

The full skill is in [`skills/night-shift/SKILL.md`](skills/night-shift/SKILL.md).

## Where it comes from

Built while shipping a fintech app solo with Claude Code: around twenty milestones, many of them
built overnight, from backend and migrations to iOS and Android screens.

## License

MIT
