# Start a goal project in one step once its goal is approved

`goal-project-start` · Task · feature, workspaces, dobby, orch · starting · Worktree-Create

Depends on: [`project-goal-and-budget`](design-project-goal-and-budget.md)

Decided by the operator on 2026-12-26.
The project's body holds the whole design this is a part of.

## What it does

Once the operator has approved a project's goal, one step makes the project ready to run by itself:

- its own beam, with a dobby and an orch that run;
- auto on for that beam alone, whatever the rest of the repository has;
- whether the end goes through a pull request, as set for the project.

Today a new beam gets no dobby or orch before `lym adopt <slug>` and `lym beam start <slug>`,
so auto set for that beam alone does nothing until then.

## Bounds

- The step refuses a project whose goal the operator has not approved.
- The approval is what turns auto on: no agent can turn it on for a beam in another way than today.
- Auto goes off for the beam when the goal is reached or a limit ends the work.
- A step that stops halfway can be run again and goes on from there.
- The beam lands on its parent only on the operator's approval, with a pull request or without.
