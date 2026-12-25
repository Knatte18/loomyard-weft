# P2 A project works by itself towards a goal

Rendered 2026-12-25 19:27 UTC; every age below is as of then.
Under: [Board](README.md).

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 46m · Owner `neve`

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
| T2 | **Give the auto button of a beam a third value, inherit**<br>• The auto button of a beam goes through off, on and inherit, where inherit follows the parent | [`auto-button-inherit`](design-auto-button-inherit.md) | darn · solid | starting · Worktree-Create | neve |  | 48m<br>0m | reed, workspaces |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Work a project towards a goal, driven by its beam's orch**<br>• One prompt states a goal; the orch runs rounds of tasks, and an independent agent judges whether it is reached | [`project-goal`](design-project-goal.md) |  | 54m<br>46m |  |
| F3 |  | **Decide the open points of goal-driven projects from the study**<br>• Eight decisions the study asks for, and four findings that change the design | [`goal-driven-research-decisions`](design-goal-driven-research-decisions.md) |  | 37m<br>37m | orch, workspaces |
