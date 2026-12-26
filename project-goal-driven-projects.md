# P2 A project works by itself towards a goal

Rendered 2026-12-26 09:14 UTC; every age below is as of then.
Under: [Board](README.md).

[`goal-driven-projects`](design-goal-driven-projects.md) · Age 14h · Owner `neve`

One goal from the operator, worked by the beam orch until an independent agent finds it reached

## Aim

The operator gives one goal, and a project works towards it by itself until its checks pass.
The study behind the design is `docs/research/goal-driven-research.md`; where it differs from this text, this text holds.

## The design, decided by the operator on 2026-12-25 and 2026-12-26

1. **Groundwork.** A `groundwork` task, from any project or the root, studies the idea and whether it is feasible.
   Its report becomes a `dossier` note. The operator does not wait for it.
2. **The operator judges the dossier.** On a yes, the goal project is made.
3. **The interview.** A `motif` run interviews the operator, mostly from the dossier.
   Its record holds the goal, the checks, each a must or a should, and a budget of hours, runs and evaluations.
   The operator approves it, and then leaves.
4. **The start.** The project gets its own beam, dobby and orch, with auto on for that beam alone.
   The approved goal is the operator's yes for each `feature` task the goal needs.
5. **The work.** `raddle` makes the first round of tasks. The beam's orch drives the whole, and makes as many tasks as it wants.
   A bug found on the way is filed in the project, never in the root.
6. **The evaluation.** When the work runs dry, an independent evaluation tries the result and files marked notes.
   It is an ordinary task first, before any new role is built.
7. **The end.** The goal is reached when its checks pass; other findings stay notes.
   At a limit, or after two evaluations with no progress, running tasks land and no new one starts.
   The work then waits for the operator's approval, with a pull request or not as set per project.

Agents and what they build run with the user's own rights for now.
Tenter, which is being rewritten in its own repository, comes in later.

## After the parts

The operator chooses a game, and it is the first real use: a demo of a project that runs from a goal.
Each time the operator has to step in is a fault to fix.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Add the groundwork profile, whose run turns its entry into a dossier note**<br>• A study of whether something can and should be built stores its report on the board as a dossier, and lands no code | [`groundwork-dossier`](design-groundwork-dossier.md) | darn · light |  | 1 |  | 0m<br>0m | board, profiles, darn, dobby |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Give a project a goal with checks and a budget that code holds**<br>• A project can carry checks, a budget and an approved goal; the approval covers its feature tasks, and a spent budget starts nothing new | [`project-goal-and-budget`](design-project-goal-and-budget.md) | darn · solid | T4 |  |  | 0m<br>0m | board, dobby, orch |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Let the interactive Discussion interview the operator for a goal project**<br>• For a goal project the interview asks what the operator pictures, writes checks and a budget, and the operator approves the record | [`goal-interview`](design-goal-interview.md) | darn · light | T6 |  |  | 0m<br>0m | loom, stencil |

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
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
