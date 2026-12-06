# Arbiter rulings stay on the run, never as board notes

`arbiter-rulings-off-board` · Task · enhancement, arbiter, loom, shed, board · starting · Worktree-Create

Depends on: [`autonomy-core`](design-autonomy-core.md)

## Seen (orch, 2026-12-06)

- Every time the arbiter settles a review escalation after a task's scope closed, it files its ruling as a board note titled `Decision for <slug>: <the whole ruling>`, with the type label `enhancement` and no project.
- These notes are no work: each records a call on one running run, and the orch removes it by hand after the run lands.
  On a busy afternoon five of them stood in P0 at once, each with the whole ruling as its title.
- The board note is the way forward the closed-scope refusal of `lym loom decision add` names (`internal/loomshed/darnwrite.go`, `internal/orchengine/prompt.go`'s `DecisionNoteTitle`),
  since the decision record takes no new entry once the scope closed.

## Operator decision (2026-12-06)

Arbiter rulings never reach the board. They stay with the run:

- The arbiter records its ruling on the run itself, in the decision record or a ruling section beside it,
  also after the task's scope closed; the run's agents and reviewers read it there.
  Its `verdict.yaml` under the run's shed directory already holds the verdict.
- Only a ruling's follow-up, work the run does not do, reaches the board:
  as an ordinary note in the task's project, titled by the work, with the module labels of what it changes.
- The parent orch's own closed-scope calls follow the same route; no `Decision for <slug>:` note is filed by anyone.
- The run's change description names each ruling it received, so the landing keeps the record.
