# Bind an intake vetting to the comments the operator read

`intake-vet-binds-comments` · Note · bug, board, dobby

Depends on: [`intake-outsider-before-board`](design-intake-outsider-before-board.md)

## Seen

`intake-outsider-before-board` lets the orch import an outsider's issue with `"vetted":true` once the operator has vetted it.
That flag vouches for whatever the import's own fresh read finds,
so an outsider's comment added after the operator read the issue lands unvetted in an ordinary note that triage may turn into a task.
Its Code review raised this as F3; the parent ruled it in scope, but the round was accepted before the ruling took effect.

## Idea

Bind the vetting to what was read.
The import payload carries the number of comments the operator vetted,
and `intakeImport` refuses when the fresh read's comment count differs, naming the new comments as the way forward.
An edit of the issue body or of an existing comment stays unseen, since `hubissues.Issue` and `hubissues.IssueComment` carry no update time;
that gap is accepted.
