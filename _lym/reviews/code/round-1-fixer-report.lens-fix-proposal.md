```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F2, F4, F5, F6).

One finding:

- **LOW**: `_lym/landing/summary.md`, `## Design decisions`, "The added flows spent 0.09 to 0.62 s outside their subtests".
  The 0.62 s upper end belongs to `TestFinalizeQueue_LandsABatch`, which keeps its old name and so is not one of the added flows.
  The new names in the per-test table (`SingleRunLockAndBackstop`, `BatchLeavesOutRuns`, `BatchGivenUpForItsLeader`, `BisectionStops`, `IndexRowOfHandLandings`) span 0.09 to 0.24 s.
  0.09 to 0.62 s is the range over all the split halves, so "The split flows" would be accurate.

No case found against the other proposals:

- **F2's subtraction method:** it would break with parallel subtests, but no test in the table has any according to the `=== PAUSE` lines of `.scratch/fix-after.log`.
- **F4:** the deletion leaves a sound sentence.
- **F5:** the flag stays on the one fixture that `step` reuses, and the only caller of `makeBoardOriginRefusePushes` is in the parent-push flow. `queueHub.at` copies the fixture, but no queue phase sets the flag.
- **F6:** `lym loom validate-description` accepts `hub`.

Throwaway repositories created: none.

Tool calls:
- One grep of `.scratch/fix-after.log` for paused subtests; my context showed only the top-level result lines.
