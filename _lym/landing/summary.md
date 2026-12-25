# Study what goal-driven agent work needs, and what lym lacks for it

Adds the report `docs/research/goal-driven-research.md` and its entry under `autonomy` in the research index.
No code changes.

The report asks what it takes for a set of agents to work for hours from one prompt to a stated goal, such as a small game.
It compares published experiments, papers and Claude Code's own features with what the code here does.

- **What exists:** isolated worktrees, gated landings, separate reviewers, resumed sessions and usage-limit waits.
- **What is missing:** a goal with checks, a judge of a whole project, a way to start and use the built program,
  and a limit on rounds, total time or cost.
- **What blocks a goal project with auto on for its beam alone:**
  - a new beam has no dobby or orch of its own, so no autonomy module acts for it;
  - `feature` work always waits for the operator;
  - a note that a run's agent files without a project falls outside the beam;
  - a beam reads as drained while notes stand open in it.
- **What the sources say about judges:** an independent one helps, but is lenient,
  so the report recommends that checks which run decide the verdict.

It also holds one table of the gaps with sizes, options with a recommendation for each, eight questions for the operator,
and a first trial that needs almost no code.

## Design decisions

- The sizes of the missing parts are estimates against comparable code, and nothing was prototyped.
- Figures from outside sources are marked as measured or claimed, and most come from vendors with a single run.
- Cost figures for runs in this repository come from `lym report cost --since 2026-12-11`.

## Not run

No trial was started.
Whether a C# game can be drawn, steered and captured on a machine without a screen is untested, and the report says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
