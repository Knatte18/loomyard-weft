# P2 A project works by itself towards a goal

Rendered 2026-12-25 18:50 UTC; every age below is as of then.
Under: [Board](README.md).

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 9m · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

## Aim

The operator gives one goal, and a project works towards it by itself until an independent agent finds that it is reached.

## Plan

- `goal-driven-research` finds out what such work typically takes, what lym has and what is missing.
- `project-goal` holds the design so far: what the operator has decided and what is proposed.
- `auto-button-inherit` lets auto be on for one beam alone, or follow its parent.

The operator plans the rest with the orch once the study is in.
More entries are expected.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Study what goal-driven agent work needs, and what lym lacks for it**<br>• What it takes to run agents by themselves to a goal, what lym has and what is missing | [`goal-driven-research`](design-goal-driven-research.md) | darn · research | landing · Finalize | neve | `A [1]` | 9m<br>9m | orch, workspaces |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Give the auto button of a beam a third value, inherit**<br>• The auto button of a beam goes through off, on and inherit, where inherit follows the parent | [`auto-button-inherit`](design-auto-button-inherit.md) | darn · solid |  |  |  | 11m<br>9m | reed, workspaces |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Work a project towards a goal, driven by its beam's orch**<br>• One prompt states a goal; the orch runs rounds of tasks, and an independent agent judges whether it is reached | [`project-goal`](design-project-goal.md) | T7 |  | 17m<br>9m |  |
| F3 |  | **Decide the open points of goal-driven projects from the study**<br>• Eight decisions the study asks for, and four findings that change the design | [`goal-driven-research-decisions`](design-goal-driven-research-decisions.md) | T7 |  | 0m<br>0m | orch, workspaces |
