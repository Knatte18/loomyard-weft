```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** fix-code-correctness check of the code changed by the fix round.

I walked each changed function and branch against concrete inputs, including its call failures, and found no wrong result and no broken caller:
- `CoveredError`, `heldLine` and `CoverageOf`
- `nextPauseEpisode`, `stoppedWhileCovered` and `holdLiftedSince`
- the `DobbyRuns` field
- `rewriteBoltHold` and both of its call sites in `SyncBoltHold`
- `boltHoldRefusal`, whose format arguments line up

The new rows for the defects (`HoldLiftedAt`, the bolt-hold ordering, the in-place move) would each fail with the defect in place, as would the rows for the lift guards and the done-run drop.

One finding:

- **LOW**
  - **Changed text:** `stoppedWhileCovered` in `internal/dobbyengine/pauselift.go`, and the "What counts as the hand-back" bullet in `_lym/landing/summary.md`.
  - **Summary:** the summary still states an absolute bound that the truncated comparison no longer holds.
  - **Evidence:** the summary says "This is deliberate: a run stopped before the pause must never be resumed by its lift." The code now compares `StoppedAt` against `PausedSince.Truncate(time.Second)`. A run that stopped at 12:00:00.2, before a pause at 12:00:00.8, is therefore recorded as the hand-back and resumed at the lift, if the dobby first sees it under that pause. The bullet gained "compared to the second", but the "must never" sentence was left unqualified.

I made no further tool calls.
