```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. Task: run the fixer's changed branches step by step and check that each added test fails with its defect in place.

**MEDIUM — F8's fix does not keep the stored end time.**
- Changed text: `internal/gatefixer/rowgate.go` `waitThenRun` (new `store.markEnded` call) and `internal/gatefixer/rowstore.go` `markEnded`.
- Summary: the stored end time is overwritten by the later wait's own time, so the fixer time is still overstated.
- Evidence, run step by step:
  1. An entry without the fixer waits on a fixer that ended interrupted. `markEnded` stores T1, and the record stays live.
  2. The named entry later waits on the same record with `replace=true`. `wait` calls `Await`, which for a gone strand re-classifies it and sets `result.EndedAt = now` at that later poll (`await.go:111-116`, T2 greater than T1).
  3. `wait` returns `endedAt: result.EndedAt` (`rowgate.go:342`).
  4. `waitReplacingInterrupted` then calls `store.markTerminal(rec.StrandGUID, outcome, "")` (`rowgate.go:296`).
  5. `markTerminal` at `rowstore.go:143` sets `EndedAt` whenever `outcome.endedAt` is non-zero, with no check for an end time already held.
  6. The record ends with T2, which is the overstatement F8 reports.
- The review's premise, that `markTerminal` keeps a stored end time, holds only for an outcome with no end time. This path always carries one.
- Only the `waitThenRun` call to `markEnded` is wrong, in this path. `markEnded` itself works.
- Test gap: `MarkEndedStoresAnEndTimeOnceAndLeavesTheRecordLive` tests `markEnded` alone. No test drives the wait, mark, wait sequence, so none fails with the defect in place.
- Suggested fix: make `markTerminal` keep a non-empty stored `EndedAt` for an interrupted outcome, or have `waitThenRun` pass the stored time. Add a `rowgate` test over the two-wait sequence.

**Checked and holding, no findings:**
- `rowVisitDir` and `adoptLegacyVisitDir` hold for each input I ran:
  - Visit directory missing and legacy present: parent created, rename done.
  - Visit directory present: no move.
  - Both absent: no-op.
  - Rename failure: error names both paths.
- Both callers of `rowVisitDir` are updated: `gateFixerSeam` and `TestRowVisitDir`.
- `filesUnderDirAtTag` recurses correctly, and a missing directory returns empty. The sorted result matches the expected list in `TestListLanded`.
- The `FixerTally` additions are counted in `add` and `merge`, and rendered in the header and columns. The distinct-tag count is correct.
- The `gateFixerRecordsDir` test and the `TestRowVisitDir` adoption row fail with their code broken, which the fixer's own red-check showed.

No throwaway repository created.

Tool calls: 1. I read `internal/gatefixer/await.go` lines 60-150. My context lacked `Await`'s end-time stamping, which F8's premise rests on.
