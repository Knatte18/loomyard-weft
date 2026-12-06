```yaml
lens: fix-consistency
outcome: reported
```

No findings in the code or tests. The change description at `_lym/landing/summary.md` went stale in several places, listed below.

Lens: fix-consistency, over the change set from commits `facb4502b`, `94c532233` and `8f3fa1cc0`.

**MEDIUM — `_lym/landing/summary.md:16`**
- It says "The `afterRunSettingsCarrySave` test hook and `EnsureFailingRunSettingsCarry` are gone; `carryMovedRunSettings` takes no hooks."
- F2 restored both, and `carryMovedRunSettings` takes `hooks walkHooks` again, so the line now contradicts `walk.go` and `export_test.go`.

**MEDIUM — `_lym/landing/summary.md:26`**
- It says `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` "drops the failed-carry walk (the carry's failure and the stale stamp are tier0 rows)".
- F2 put that walk back, so the line is false.
- Its other drops (current-overview walk, broken-heddle walk) still hold.

**MEDIUM — `_lym/landing/summary.md:27`**
- It says `TestEnsure_MovesKeysAcrossModules` "drops its second walk and its failed walk".
- F5 folded the second walk back, so only the failed walk is still dropped.

**MEDIUM — `_lym/landing/summary.md:28`**
- It says `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove` "drops its mid-merge row".
- F1 restored the `MidMerge` row, so the claim is false.

**MEDIUM — `_lym/landing/summary.md:31` and `:40-41`**
- Line 31 lists `TestEnsure_UnpushedHubWideCommit` among the removed tests.
- Lines 40-41 say it "is dropped" and call its replay "the Bolt write's own behaviour".
- F3 restored it, and the review rejected the Bolt-behaviour premise, so both passages are wrong.

**LOW — `_lym/landing/summary.md:15`**
- It says "the prime's mid-merge and uncommitted-`beam.yaml` holds now log one message that names both facts".
- After F6 the `uncommitted` attribute is left out of the log line when the prime is mid-merge, so "both facts" overstates.

**LOW — `_lym/landing/summary.md:60`**
- The `func Test` count row says 29 after.
- Restoring `TestEnsure_UnpushedHubWideCommit` adds a top-level test, so the count should be 30.
- This is a measured figure, so it can only be re-counted, not hand-edited.

**LOW — `_lym/landing/summary.md` Measurements and the F5 trailers**
- The after-timings (11.73 s and 6.54 s) were taken at `a3876199d`, before the restored walks and tests.
- Both `Loosened-Check:` trailers in `94c532233` cite those figures as their cause.
- The Measurements table now describes a different test set than the one in the tree.
- The F4 ruling will probably force a re-measurement anyway.

**Comments and sibling text**
- No other mismatch in the changed comments, doc lines or siblings.
- The `ensure_integration_test.go` header, the restored test docs, and the `walk.go` and `export_test.go` doc lines agree with the code.

Tool calls: 1, a grep of `_lym/landing/summary.md`, `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and `docs/research/README.md`, because my context did not hold the change description or the research notes. No throwaway repositories were created.
