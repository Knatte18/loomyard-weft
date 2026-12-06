Fixed all three listed failures in one commit, `fix: point the closed-scope escalation reason and stale test wording at the decision rule route`.

- `TestBouncer_DecisionEscalation` closed-scope case and its at-the-cap case, Reason:
  `escalationReason` in `internal/shedadapters/bouncer.go` still told the parent to file every other call as a board note.
  On a closed scope it now names `lym loom decision rule <slug> --by parent` and filing only outside work as a board note in the task's project.
- `TestBouncer_DecisionEscalation` at-the-cap case, ParentNotice:
  the test expected the old wording "file every other call as a board note".
  I changed it to the notice's current wording, "file only work the run does not do as a board note in the task's project".
  The assertion was stale and is no weaker.
- `TestDarnWrite_Call` stop-marker case:
  the test expected `lym board upsert` and `kind note` in the Reason.
  I changed it to expect `lym loom decision rule` and "board note in the task's project", which the stop way forward now says.

`lym loom fmt` changed nothing.
`lym gate test --gate darn-write` passed on tier1 and tier0 guard with no failures.
Nothing left unfixed, and the worktree is clean.
