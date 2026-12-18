```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over this round's change set (F1, F5 code and tests).

no findings

What I traced, by input:
- **Paused wait, both `Finalize` sites:** the reason travels with `parentlock.ErrPaused` through `parentMergeTip` to `lockEnding`, which halts and sets `ClearPauseAfter`. With a cancelled context, `halt` returns the cancellation error and the flag stays false.
- **Paused wait, `DependencyAwait` rows:** `MergeParent` passes the reason and error through `entries_dependencyawait` to the row, which returns a halting Stuck that spends the pause. A cancelled context returns the error and leaves the pause recorded.
- **Engine write:** `pause_after` is cleared only when it names the halted row and the verdict has `Halt` set. A failed status write leaves the pause in place.
- **Changed signatures:** `persistHalt` and `persistMarked` callers are updated. `ensure` has two production callers, and both handle the new non-nil error.
- **Wrappers:** the ones I searched change `pointer.Reason` in place, so they do not drop the new field.
- **Lock queue wording:** `Acquire` calls `OnWait` before `Paused`, so `holderSlug` is empty only for a queue stretch.
- **Tests:** the fixer's red-check run showed all four added or changed assertions failing with their code broken.

Tool calls:
1. One grep for `Acquire`/`Paused:` callers, `OutputPointer` rebuilds and the `OnWait`/`Paused` order in `parentlock/acquire.go`. My context had not shown the wrappers or the acquire loop.

No throwaway repositories created.
