```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed (F1, F3, F4); F2 was fixed differently, so it is outside this lens.

no findings

- **F1 (`absent_wait` on the waiting line):** I found no case where it is wrong. The absent bound is counted per `awaitParent` call and the line is logged once per call, so the value holds on a repeated wait too. No test or reader depends on the line's fields in what the context shows.
- **F3 (`if needsAnchor {`):**
  - After a give-up, `parentDeadline = f.now()`, and `placeLocked` returns `waitAgain` only while `f.now().Before(parentDeadline)`, so the loop does not come back.
  - A cancel returns from `takeLock` through `ctx.Err()`.
  - In the real-time race, `awaitParent` returns at once, either nil for a settled parent or the parent-bound reason. `placeLocked` then anchors or falls back, so no second wait or spin arises.
  - The retained comment above the loop still holds.
- **F4 (`ACancelLogsNoGiveUp`):**
  - With `ctx.Err() == nil` removed, the first sleep cancels, `awaitParent` returns `context.Canceled`, the Warn line is logged and the subtest fails.
  - The harness window appears on the first query, so that first sleep is the parent wait and the pass is not vacuous.
  - The enclosing test's not-parallel comment covers the new subtest's log capture.

Tool calls made: none.
