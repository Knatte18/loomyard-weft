```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F4 change set.

Findings whose set I left unchecked: none.

1. **MEDIUM**: `internal/dobbyengine/doc.go`, run watch bullet ("A derived state of halted is no stop of its own only while the child part was read this tick, or is unchanged since a read that matched the listing").
   - The bullet omits the condition that the listed child status is there, so it states a behaviour the code does not hold.
   - Evidence: `runwatch.go` sets `childCurrent = !written && !run.ChildStatusModified.IsZero()`. With the pair gone, a not-found read records a zero `ChildSeen`. The next tick is then "unchanged since a read", yet halted is told, as the new row `AHaltedStateOverAChildKeptFromAGoneStatusIsAStop` pins.
   - The `readWatchedRun` doc and `_lym/landing/summary.md` carry the condition; this bullet does not.

2. **LOW**: `internal/battencli/dobbyreads.go`, comments left stale by the new skip causes.
   - `unreadableRunRecords` (about line 232) still says it keeps an episode for a run "whose tracked records or act inputs do not read". It now also covers a failed pair lookup, a failed child status stat, and a status written during every judgment.
   - The `dobbyRunViews` doc says a nil `acts` "leaves in every run whose records read". A run written during all `maxJudgePasses` passes is now left out although its records read.
   - The code-tip branch comment "A read that fails keeps the first judgment" does not cover the exhausted-passes error, which also keeps it.

Outside my lens: `TestDobbyRuns_PairAtItsOwnAnchor` in `internal/beamcli` asserts on these views and is tier 1, and the gate output I saw ran only tier 0 on `dobbyengine` and `battencli`. From reading `battenRunsWhere`, its invalid-anchor case still errors before the new skip.

No throwaway repository created.

Tool calls:
- grep over `internal` and `docs` for the old rule wording: my context held only the files named by the review.
- grep for tests, callers and docs of `ChildStatusModified`, `DobbyRunsOf` and the old warn texts: those sites were not in context.
- read of `dobbypairanchor_test.go` plus a grep for the `DobbyParents` methods: the test was not in context.
- read of the invalid-marker case and `battenRunsWhere`'s filter: neither span was in context.
