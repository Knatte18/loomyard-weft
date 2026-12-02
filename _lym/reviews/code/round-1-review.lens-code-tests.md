```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test that fails if that behaviour breaks.

**Behaviours and the tests that pin them**

1. **`updateRelaunchRecord` folds held ended waits into every write** (`stop.go:90`). Pinned by the new `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut` (`usagelimitwait_test.go:629`).
   - Tracing the old code by hand: both wait writes fail on the 0o555 directory, so the file keeps the zero-wait record saved at setup.
   - The relaunch-mark write then reloads that record with no fold, so `len(record.UsageLimitWaits) == 0` and the test fails as it should. Covered.
2. **The fold moved out of `beginUsageLimitWait` and `finishUsageLimitWait`** (`usagelimitwait.go:122`, `:139`). The second wait's begin write now folds through `updateRelaunchRecord`.
   - Pinned by the harness row `AWaitTheRecordNeverTookStillCountsOnceALaterWriteSucceeds` (`usagelimitwait_test.go:555`, `h.waitsRecorded(t, 2)` at `:594`). Covered.
3. **`updateRelaunchRecord` keeps the held list when a write fails** (`stop.go:95-99`, the clear runs only on success). No test pins this: none.
   - In the new test the held list is empty during both failing writes. `finishUsageLimitWait` appends the ended wait only after its own write has failed (`usagelimitwait.go:147-150`).
   - The harness row at `:555` also makes the directory writable before any later write runs.
   - So a mutation that empties `run.unrecordedUsageWaits` on every return, error or not, passes every test.
4. **`updateRelaunchRecord` empties the held list after a successful write on a record that is not terminal** (`stop.go:97-98`). None.
   - The fold is idempotent (`endOrAppendUsageLimitWait` only ends unended waits or appends a missing one).
   - `observePause` skips a held wait the record already holds ended (`wait.go:522-525`).
   - So the clear has no observable effect a test could check. No finding, since a single case that is neither critical nor known to have broken needs no test.
5. **The terminal ("stopped") branch keeps the held list** (`stop.go:97`, `!stopped`). None. No finding, for the same reason as item 4: the record is terminal and the deadline is already settled.
6. **`clearUnrecordedUsageWaits` removed.** This is a deletion with no behaviour of its own, and items 3–4 cover it.

**Findings**

- **MEDIUM, design (test economy, uncovered behaviour)**
  - Location: `internal/shuttleengine/usagelimitwait_test.go:629`, `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut`.
  - Summary: no test catches a break in keeping an ended wait across a failed record write.
    The goal's idea is "keep an ended wait in memory until a record write that includes it succeeds", and a lost held wait means the record permanently misses data.
  - Evidence:
    - `stop.go:95-99`: the clear sits in the `else if !stopped` branch.
    - `usagelimitwait.go:147-150`: the held list is filled only after the end write fails.
    - In the new test, no failing write runs while the held list is non-empty: `usagelimitwait_test.go:131-136` of the diff, with `beginUsageLimitWait` and `finishUsageLimitWait` followed at once by the chmod to 0o755.
  - Fix: in that test, call `run.updateRelaunchRecord(func(rs *RunState) { rs.RelaunchingAt = "marked" })` once more while the directory is still 0o555, after `finishUsageLimitWait`, and require that it returns an error.
    Then make the directory writable and keep the existing successful write and assertions.
    The final write then carries the wait only if the failed write kept it, which also matches the board's "two writes fail and the third carries" framing.

Tool calls: none, and no throwaway repositories created.
