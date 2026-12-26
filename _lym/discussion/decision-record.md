## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-808d44 -->
- Ruled by arbiter on 2026-12-26, on finding F6, at round 1 at Code-Bouncer of run goal-project-start: Accept the gap: this task does not turn auto off on a reached goal, since no record says a goal is reached; leave goalWorkOf as it is.
  Follow-up work outside the run, filed as the board note goal-project-sta-followup-808d44 (Turn auto off for a goal beam when its goal is reached).
<!-- /lym:ruling arbiter-r1-808d44 -->
