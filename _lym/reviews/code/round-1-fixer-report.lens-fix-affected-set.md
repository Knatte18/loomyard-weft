```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens, checking that the fix covers every member of each finding's set.

Unchecked findings: none (F1, F2 and F3 searches rerun).

1. **MEDIUM**: `_lym/landing/summary.md` was not updated for the F1 fix, so the change description states behaviour the code no longer has.
   - Line 20 says the reader "takes the child status file's write time as the start of the stop". It now takes batten's recorded episode through `battenshed.StopEpisode` and falls back to the file time only when no episode matches the child's state.
   - Line 29 says "The run watch passes no 'arbiter first seen off' time to `StopHold`, since it keeps no such memory: a stop whose arbiter is off is not held." The reader now passes `offSeen` from that record (`internal/beamcli/dobbyrunwatch.go`, `StopHold(..., offSeen)`).
   - The "The run watch holds a stop the arbiter holds" bullet and the test list at line 35 also omit the F2 narrowing and the new `TestArbiterHoldsChildStop` and `TestRunWatch` rows. This part is LOW.
   - If the summary is edited, `lym loom validate-description` has to run afterwards.

The code sets are otherwise covered:
- **F1:** the only non-test `StopHold` callers are batten's `eligibleStopHold` and the run watch reader, and both now time the stop by the episode.
- **F2:** every cause in `watchStop` other than the child's halt is excluded from the hold, and `doc.go` states it.
- **F3:** the one reader is now tested.

Tool calls:
- grep for `StopHold(`, `HoldReading(` and `StopEpisode` callers (F1): my context lacked the full caller list.
- grep for statements of the arbiter hold across `internal` and `docs` (F2): my context lacked the sites outside the files read.
- grep of `docs/overview.md` and `_lym/landing/summary.md` for "arbiter": neither file was in my context. The `docs/overview.md` part failed on a regex limit, so that file is unchecked.

No throwaway repositories were created.
