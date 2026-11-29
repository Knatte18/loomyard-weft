```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed (fix-proposal lens).

1. **MEDIUM** — `internal/boardengine/queue.go`, `queueStamps` doc comment (F11): "A move to last may therefore stamp up to one second past now, when the task before it is that recent" states a bound the code does not hold.
   - Evidence: `times[at] = later(times[at-1].Add(time.Second), now)` has no upper bound relative to `now`.
   - Two moves to last in the same second: the first stamps the moved task `now+1s`, and the second stamps its task `now+2s`. Each further move adds a second.
   - A predecessor stamped by a machine whose clock runs ahead gives any excess. The new row `LastAfterAStampPastTheMoveTimeTakesASecondMore` stamps `at(21)` at move time `at(5)`, 16 s past now.
   - The comment should say the moved task takes one second past the one before it, which may lie past now, with no figure.

2. **LOW** — `internal/boardengine/store.go`, `MergeTasks` stamp carry (F4): the proposal carries only a non-zero `Released`, so a released task with no stamp can still lose its place in a merge into its own slug.
   - Evidence: the same function sets `incoming.Created = s.oldestCreated(incoming.Created, removeSlugs)`, and `queueTime` falls back to `Created` when `Released` is zero.
   - Case: task `a` was released before stamps existed (created in November) and is merged with a January note into `a`. `a` then jumps ahead of every task released since January.
   - The fix also removed the `_lym/landing/summary.md` bullet that said a merge sorts the task by the oldest created date. That is still true for unstamped tasks.

I built no failing case for the other as-proposed changes (F1, F2, F3, F7, F8, F9, F10). I did not check whether any `cmd/lym` test reads the changed board skill or the `queue` help text; the fixer's gate runs did not include that package.

Further tool calls: none.
