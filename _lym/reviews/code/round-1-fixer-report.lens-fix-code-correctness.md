```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F4 change set.

no findings

Traces behind that verdict:
- **`placeWindow` with `if needsAnchor`:** after a give-up, `parentDeadline = f.now()`, so `placeLocked` takes the fallback and the loop does not come round again. If real time crosses the deadline before the loop's top, `awaitParent` returns nil for a settled parent, or returns at once with the context error or the parent-bound reason. A `needsAnchor` that first turns true under the lock still waits, because `parentDeadline` is zero there.
- **The added `absent_wait` log pair:** it is a log attribute only and changes no behaviour or caller.
- **Reworded absent-bound reason:** it is reached only when `!found` and `now >= absentDeadline`, so it is true both for an entry never seen and for one that left later. The doc comment on `awaitParent` agrees with that.
- **`NoParentEntry` row:** the expected string matches the new format with `parentName` `t9` and the 10s bound.
- **`ACancelLogsNoGiveUp`:** the window shows on the first query, so the first sleep is in the parent wait, where the cancel makes `awaitParent` return `context.Canceled`. With the `ctx.Err() == nil` term removed, the Warn line would be logged and the test would fail.

Tool calls: none.
