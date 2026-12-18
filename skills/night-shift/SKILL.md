---
name: night-shift
description: Plan and run long, unattended builds ("overnight runs") with Claude Code. Use when the user wants a multi-step milestone built while they are away, asks to write a milestone plan or run prompt, or asks to resume, hand over or review such a run. Covers the files that carry state between sessions, the step loop, gates, cautious defaults instead of stopping, handover, and handing simple well-specified steps to cheaper subagents.
---

# Night shift

A long run is a session that builds a whole milestone without the user present. It works when
nothing important lives only in the chat: the rules, the plan, the history and the open questions
are files in the repository, so any fresh session can pick up with no context, and the user can
review everything afterwards.

## The files

Create the ones the repository lacks; keep their names stable once chosen.

| File | Holds | Written by |
|---|---|---|
| `CLAUDE.md` | Rules that never change: hard constraints, security, commit format, what to read first | The user, rarely changed |
| `plan/00_master_plan.md` | Architecture, milestone order, a dated status line at the top | Updated at each milestone start and end |
| `plan/M<n>_<name>.md` | One milestone: goal, steps, gate, session prompt, handover | Planned with the user, run by the session |
| `docs/RUNLOG.md` | One dated line per event, oldest first. The memory between sessions | Every session, every step |
| `docs/questions-for-<party>.md` | What the session could not settle, per party (user, vendor, lawyer) | The session, instead of stopping |
| `docs/manual-checks.md` | Steps only a human can do (consoles, stores, secrets, phones) | The session |
| `docs/decisions-<date>-<topic>.md` | Durable decisions later plans can cite | Written after the user decides |

## Writing a milestone plan

Plan with the user first; run only after they approve. A plan has:

1. **Goal**, and a short "Not in this milestone" list.
2. **Depends on**: people, accounts, other branches. Mark steps that wait on them as drafts.
3. **Decisions for the user before the run**: each with a proposed default. Ask these before
   starting, never in the middle of the night.
4. **Decisions, numbered.** Every settled decision gets a stable id (`D1`, `D2`, …) and one line.
   Steps and agent briefs cite the ids they depend on; a decision made during the run gets the next
   id and a RUNLOG line. Nobody re-decides a numbered decision.
5. **Steps**, numbered and grouped. Each says what to build, the exact files it may touch, the
   decisions it depends on, and how to check it (tests, lint, a command, screenshots). A step that
   cannot be checked is too vague: split it.
6. **Waves**, when steps can run in parallel (see below).
7. **Who does each step** (see Delegation): a table with step, who, and why.
8. **Only the user can do**: logins, approvals, uploads, real money, anything outside the repo.
9. **Gate**: concrete, checkable conditions that end the run.
10. **Session prompt**: the block the user pastes to start the run.
11. **Handover**: empty, filled at the end.

Before writing, check the repository for the next free milestone number and for other branches or
sessions working on the same files.

## Running a milestone

1. **Read**: `CLAUDE.md`, the milestone plan, `RUNLOG.md`, the previous milestone's Handover.
2. **Isolate**: a branch named after the milestone, from an up-to-date base, preferably in its own
   git worktree so the user's checkout and other sessions are untouched. Milestones may be stacked
   on the previous milestone's branch when they depend on it.
3. **Loop per step**:
   - build;
   - run the step's checks, plus the existing test suite;
   - commit with `M<n> step <k>: <what>` and the trailers below;
   - append one RUNLOG line: date, step, branch, what changed, test counts, who did it (main or the
     delegate's model), anything surprising.
4. **When unsure, do not stop.** Take the conservative reading (off by default, store less, refuse
   rather than guess), build behind a flag or config value if needed, write the question with what
   was built and what an answer would change into the right questions file, and continue.
5. **Stop** at the gate, or at an "only the user can do" item that blocks everything left. Never
   start the next milestone.
6. **If the plan is wrong**, say so in RUNLOG and the Handover, change the minimum needed to keep
   going, and do not silently rewrite the scope.
7. **Hand over**: fill the Handover section (state, how to run it, what deviated, what is open, what
   the next session must know), update the master plan's status line, push, and open a draft pull
   request.

### Commit trailers

Every commit carries trailers, so git itself records who wrote what:

```
M<n> step <k>: <what>

Agent-Run: m<n>-<name>
Agent: main | <subagent name>
Model: <exact model id>
Step: <k>
```

Plus the attribution line the environment asks for. Commits by a delegate's work name the
delegate's model, even though the main model makes the commit.

### Waiting on CI

Never spend model turns watching checks. Start a background command that waits on the checks
(for example `gh pr checks <pr> --watch --interval 60`, killed after a set number of minutes),
writes a log, and exits 0 on pass, 1 on failure, 2 if still pending. Carry on with other work.
On failure, read only the tail of the failing log.

## Waves

Steps that can run at the same time are grouped into waves:

- Each step lists its exact files (no globs) and the steps it depends on.
- Steps in the same wave never share a file. Files many steps need (routers, string catalogs,
  project files, the RUNLOG) are touched only in a final "integrate and verify" step of the wave.
- At most three agents at once, each in its own worktree and branch; all agents of a wave start in
  one message.
- After the wave: check that no agent touched a file outside its list, then bring the branches in
  one by one in step order and run the full checks. One attempt at a conflict; if it fails, the
  main model resolves it.

## Delegation to cheaper agents

Hand a step to a cheaper subagent (a mid-size model for most work, the smallest for mechanical
text) when **both** hold:

- the brief is complete: the subagent needs no judgement the plan has not already made;
- the result can be checked mechanically: tests, lint, a diff, screenshots.

Keep on the main model: design decisions, data models and migrations, money or other
irreversible logic, security and secrets, anything touching live external systems, and
reviewing every delegate.

Good candidates: porting a finished screen to another platform; a screen with a clear spec;
mapping tables from documentation; tests for rules the main model wrote; first drafts of long
documents; reading and summarising vendor docs with URLs; status lines and log text.

Rules for every delegation:

- Brief it like a peer: the goal, the files, the conventions, what is already decided, what done
  looks like. The brief is all the context it gets.
- Independent steps that touch different files can run in parallel.
- Give the delegate the step's file list and the decision ids it depends on, with their text.
- The delegate does not commit. The main model reads the diff, reruns the checks, then commits.

### Escalation

A delegate stops and hands back, without guessing, when it meets:

- a question no numbered decision answers;
- a risky area: money, auth, tokens, personal data, schema or migrations, API contracts;
- a file outside its list, or more than the step described.

It returns `escalate:` with what it found, what it changed so far, and the question. The main
model decides (a new decision id if needed), then finishes the step itself or sends a new brief.
Partial work is kept or discarded by the main model, never by the delegate.

### Review

No agent reviews its own work. For a step with real logic, a separate reviewer agent (a mid-size
model, the strongest for money, security or data steps) reads the diff against the step and its
decisions. Then: one fix, one re-review, one final fix, and stop. What is still open goes to the
Handover for the user; the loop does not continue.
- RUNLOG names the model that did the step.

## The user's part

- Before: approve the plan and answer its decisions.
- After: read the Handover and RUNLOG, run the gate checks that need a device or a browser, merge,
  answer the questions files.

## Session prompt template

> Read `CLAUDE.md`, `plan/M<n>_<name>.md`, `docs/RUNLOG.md` and the Handover of
> `plan/M<n-1>_<name>.md`. Work M<n>'s steps in order on branch `m<n>-<name>`, in its own worktree.
> Follow the delegation table and the waves: brief the named subagent with its files and decision
> ids, take back any `escalate:`, have a different agent review real logic, rerun the checks before
> committing. Wait on CI in the background. When unsure, take the conservative reading and write the question to
> the questions file. Stop at each "only the user can do" item that blocks the rest, and at the gate.
> Commit per step with the trailers, one RUNLOG line per step, Handover at the end, push.
