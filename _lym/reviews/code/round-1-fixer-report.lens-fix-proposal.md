```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1, F3, F4, F6, F7, F8, F9, and F2 as changed).

**F2 (fixed differently: the read-only row calls `readDobbyRuns`, not `dobbyRunViews` with a recording `runActs`)**
- **LOW.** Changed text: row `ReadOnlyListingOfARunOwnedHereStartsNone` in `dobbyruns_integration_test.go`.
  - The `started` assertion cannot fail on this row. `start` is never passed to `readDobbyRuns`, so the check `slices.Equal(started, nil)` is true by construction.
  - The only thing that fails the row is a nil dereference when the `acts != nil` guard is removed. That is what the fixer's red-check showed.
  - A regression where `readDobbyRuns` passes a real `&runActs{startPusher: runpusher.StartIfAhead, codeTip: hubCodeTipDeps(prime)}` is not caught. The hubforge hub still lists the run, so the row stays green.
  - The review proposed a recording `runActs` for exactly that regression. The fix does not cover it.

**F1, F3, F4, F6, F7, F8:** no findings. The cases I tried:
- **F1, re-exec:** `exec` keeps the PID and the start time, so a re-exec'd dobby still matches its own earlier listing. That is correct.
- **F1, restart before the first tick:** `recordStart` rewrites the state record first, so the old listing mismatches and the reader falls back. That is correct.
- **F1, old record:** a listing with no `pid` reads as PID 0 and falls back.
- **F3:** the re-judge refreshes only `Run` and `Verdict`. Fields taken from the first reading, such as `PairKept`, `KeptSince` and the parked `NoSlot` check, are not refreshed. A code-tip wait does not change those, so I see no harm.
- **F4, F6, F7, F8:** the tests passed, and the red-checks failed as expected.

**F9:** no findings. `docs/research/loom/lym-state-map-2026-11-15.md` lists `beam/state.json` in two tables, but it is a dated research document, so it is not stale.

Extra calls:
1. `grep -rn "beam/state.json"` over `*.md` and `*.go`, to see whether another cache list besides `PATTERN-lym-files.md` needed `listing.json`. My context did not hold it.
