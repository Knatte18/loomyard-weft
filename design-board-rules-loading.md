# Load the board policy in every role that picks a recipe or profile

`board-rules-loading` · Task · enhancement, config, stencil, board · starting · Worktree-Create

Depends on: [`heddle-rules-placement`](design-heddle-rules-placement.md)

## Aim

Load each board rule in every role it concerns, as the placement rules in `internal/heddleengine` require.

## What is wrong

- Only the orch loads the `board-policy` skill, by its skill list in `internal/agentconfig/template.yaml`, and so does the board session the prime's `board` button opens.
  The triage agent, which bundles notes and makes motif tasks, loads `scribe:prose` and `ly:board`; board-tidy loads `ly:board` alone;
  raddle, which picks each part's recipe and profile, loads neither.
- `contracts/orchrole/role-triage.md` names the policy by its retired name `ly:board-policy`.
- A run's writer and a plan's card file follow-up notes (`darn-template-write.md`, `loom-template-plan.md`),
  yet they load neither board skill and their templates say nothing of `depends_on`,
  so a note that waits on its own task can name that wait only in its body.

## The change

- Add `board-policy` to the skill lists of every role that picks an entry's recipe, profile or bundle.
- Fix the retired name.
- Give the writer's and the card's note-filing lines the rule that a wait goes in `depends_on`, set with `lym board set-deps`, never in the body.
