---
round: 1
focus:
  - "internal/dobbyengine/runwatch.go, watchStop and readWatchedRun: the new comment says the child read is never older than the one Run was derived from. Check that against every path where readWatchedRun keeps the last reading's child (not re-read because neither status time moved, a read error, no status found, a child written after the listing, a nil ReadChild). Settle whether any of them can pair a halted Run with an older running or done child, so that a real stop is not told, and whether a later tick then tells it."
  - "internal/runfsm/state.go and internal/pairteardown/runread.go against the claim that halted derives from the child's state alone: Run can come from a child status other than the pair's local file (childOnOrigin), or from one the watch's ReadChild does not read. Settle whether watchStop is right for each source."
  - "internal/battencli/dobbyreads.go, dobbyRunViews, with the watch's ReadChild: settle whether the earlier mtime read closes the window for every order of writes, including how ReadChild pairs the status content with its Modified time. Also check what else the move changes: other readers of ChildStatusModified (triggerFor in passes.go), and the error and skip behaviour of the listing."
  - "Root cause against the decision record's three observed lines: settle whether the interleaving the commit message describes can produce each of them (derived halted, batten running, child running at Code-Bouncer), or whether another path can still produce such a line, for example a child status read from somewhere that lags the local one."
  - "What the orch still receives for a halted Run over a running child: look at the rows level, the dedup comparison of Run, ChildState and Episode on the following ticks, and arbiterHoldsStop. Settle whether any stop is told late, told twice or lost, and whether any line still reports a stop that is not there."
  - "Tests: settle whether the new cases in internal/dobbyengine/runwatch_test.go exercise the changed paths, and whether the read ordering in dobbyRunViews, one half of the fix, has any check that would fail if it were reverted."
---

Seed pass over the single commit db4600e17. The decision record holds only the Goal (Seen and Idea);
its Scope, Decisions and Acceptance criteria sections are empty, so the Goal is the answer key.
The fix has two halves, a read-order change in the listing and a narrowed stop rule in the watch.
The entries above ask whether each half is sound and whether together they could hide a real stop.
