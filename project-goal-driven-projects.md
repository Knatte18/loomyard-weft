# P2 A project works by itself towards a goal

Rendered 2026-12-26 09:14 UTC; every age below is as of then.
Under: [Board](README.md).

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 14h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

## Aim

The operator gives one goal, and a project works towards it by itself until an independent agent finds that it is reached.

## Plan

- `docs/research/goal-driven-research.md` holds the study of what such work takes, what lym has and what is missing.
  `goal-driven-research-decisions` lists the decisions it asks for.
- `project-goal` holds the design so far: what the operator has decided and what is proposed.
- `auto-button-inherit` lets auto be on for one beam alone, or follow its parent.

The operator plans the rest with the orch.
More entries are expected.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Add the groundwork profile, whose run turns its entry into a dossier note**<br>• A study of whether something can and should be built stores its report on the board as a dossier, and lands no code | [`groundwork-dossier`](design-groundwork-dossier.md) | darn · light |  |  |  | 0m<br>0m | board, profiles, darn, dobby |
| T6 | `draft` **Give a project a goal with checks and a budget that code holds**<br>• A project can carry checks, a budget and an approved goal; the approval covers its feature tasks, and a spent budget starts nothing new | [`project-goal-and-budget`](design-project-goal-and-budget.md) | darn · solid | T4 |  |  | 0m<br>0m | board, dobby, orch |
| T7 | `draft` **Let the interactive Discussion interview the operator for a goal project**<br>• For a goal project the interview asks what the operator pictures, writes checks and a budget, and the operator approves the record | [`goal-interview`](design-goal-interview.md) | darn · light | T6 |  |  | 0m<br>0m | loom, stencil |
| T10 | `draft` **Start a goal project in one step once its goal is approved**<br>• One step gives the project its own beam, dobby and orch, with auto on for that beam alone | [`goal-project-start`](design-goal-project-start.md) | darn · solid | T6 |  |  | 0m<br>0m | workspaces, dobby, orch |
| T12 | `draft` **Evaluate a goal project when its work runs dry, until its goal is reached**<br>• An ordinary task with a fixed brief tries the result, files marked notes, and code settles whether the goal is reached, stuck or out of budget | [`goal-evaluation`](design-goal-evaluation.md) | darn · solid | T10 |  |  | 0m<br>0m | dobby, orch, stencil |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A Go repository with a go.mod but no package yet cannot pass its Finalize gate**<br>• go vet ./... exits 1 with no packages to vet; a repository with no code yet should run no gate | [`gate-go-module-no-package`](design-gate-go-module-no-package.md) |  | 1m<br>0m | gate, landing |

## Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Work a project towards a goal, driven by its beam's orch**<br>• One prompt states a goal; the orch runs rounds of tasks, and an independent agent judges whether it is reached | [`project-goal`](design-project-goal.md) |  | 14h<br>12h |  |
| F3 |  | **Decide the open points of goal-driven projects from the study**<br>• What the operator has decided about goal-driven projects, and what is still open | [`goal-driven-research-decisions`](design-goal-driven-research-decisions.md) |  | 14h<br>5m | orch, workspaces |
