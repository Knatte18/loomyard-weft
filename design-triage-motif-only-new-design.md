# Triage makes a motif task only for new design, never from a bug or enhancement note

`triage-motif-only-new-design` · Task · bug, dobby, orch, stencil · starting · Worktree-Create

## Seen

On 2026-12-16 the triage agent at full turned enhancement note `creel-machine-mail-peer-links` into a motif task, and another enhancement became one earlier the same day.
The operator has stated before that motif is for new design only.

## Rule

A motif is for new design whose scope needs real planning, or a design that needs a Discussion with the operator.
A `bug` or `enhancement` note is darn, profile `solid` where it needs more review, unless its body records an operator decision that it needs a Discussion.
A note that seems to need a Discussion beyond that is not made a motif by triage: it is reported `waits` with the reason, for the orch.

## Where

- `contracts/stencils/beam/beam-template-triage-agent.md`, step 2 and the escalate list.
- `contracts/stencils/autonomy/autonomy-kind-triage.md`, the motif sentence.
- `contracts/orchrole/role-triage.md`, the recipe bullet.

State the rule once in shipped text every triage reader loads, and point the others at it.