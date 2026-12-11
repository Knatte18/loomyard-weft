---
round: 2
focus:
  - "internal/battencli/dobbyreads.go, dobbyRunViews, with readWatchedRun and watchStop in internal/dobbyengine/runwatch.go: for a child status written at any point during the listing (running to blocked, and blocked to running), can the derived Run, ChildStatusModified and the child part the watch holds disagree so that a stop line is sent for a running run, or a real stop is not sent?"
  - "internal/dobbyengine/runwatch.go, readWatchedRun and watchStop: when the child read fails, finds no status, is skipped because no time moved, or sees a write newer than the listing, and when the task worktree is absent here so Run derives from origin's child record (internal/pairteardown/runread.go) while readNoticeChild in internal/battencli/dobbynotice.go reports no child, does a derived halted still reach the orch exactly when the run stopped?"
  - "internal/battencli/dobbyreads.go, dobbyRunViews: when lymcwd.NamedWorktree, the child status stat or listing.Read fails for one run, what happens to that run and to the other runs of the same tick, and does it match the handling of a run whose records do not read?"
  - "The watchStop doc comment in internal/dobbyengine/runwatch.go, the run watch bullet in internal/dobbyengine/doc.go, the RunView.ChildStatusModified field doc in internal/dobbyengine/passes.go and the comments in dobbyRunViews: does each claim about how fresh the child is hold on every path the code has?"
---
