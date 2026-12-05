```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the test that pins each**

1. **A trim starts only when one is due.** This covers no trim yet, the 24-hour interval and the 6-hour wait after a landing, and it decides when cache entries get deleted.
   - Pinned by `TestTrimBuildCache`, subtest "a due trim runs and a recent one is skipped". The table rows `NoTrimYet`, `StartedAnHourAgo`, `StartedSevenHoursAgoWithNoLanding`, `StartedADayAgo`, `StartedSevenHoursAgoWithALandingSince` and `StartedTwoHoursAgoWithALandingSince` are in `internal/dobbyengine/cachetrim_test.go:218-223`.
   - `StartedADayAgo` sits exactly on the `>=` boundary of `cacheTrimDue` (`internal/dobbyengine/cachetrim.go:45`).
2. **`countLandings` sets the landing mark when it counts a fresh landing** (`internal/dobbyengine/tidy.go:191`).
   - Pinned by the same table's `StartedSevenHoursAgoWithALandingSince` row. Its harness `step` calls `countLandings` first, and the seeded record is already baselined (`cachetrim_test.go:161`, `175`).
   - If the mark were not set, that row would start no trim and would fail.
3. **The start is written to the state record and the landing mark cleared before the trim runs.** This guards the record a restarted dobby reads.
   - Pinned by the table's assertion that the state's `CacheTrim` equals `CacheTrimState{LastStart: h.now}` (`cachetrim_test.go:237`).
   - It is also pinned by subtest "a failed trim is logged and waits for the next due time" (`cachetrim_test.go:265-277`). If the start were recorded only on success, the second step would see `LastStart` still zero, start a second trim, and `trims != 1` would fail.
4. **Only one trim runs at a time, and its outcome is logged at a later tick.**
   - Pinned by subtest "one trim runs at a time and its outcome is logged once it ends" (`cachetrim_test.go:244-263`).
   - It holds the fake trim on `release`, advances the clock 25 hours past due, and asserts one trim and no log line. It then asserts the success line and a second trim once the first has ended.
5. **A failed trim is logged.**
   - Pinned by the failed-trim subtest's exact log line (`cachetrim_test.go:272`).
6. **The real deletion, `buildcache.Trim`.** The diff does not change it. Its own tests in `internal/buildcache` (`gotrim_test.go`, `buildcache_integration_test.go`) already pin it.
7. **`hubCacheTrim`'s handling of `Skipped` and errors** (`internal/beamcli/dobbyprime.go:65-80`) and **the call from `tick`** (`loop.go:886`) have no test.
   - Neither guards a record, run state or data: a break only changes a dobby log line or skips a trim.
   - Under the lens rules, a missing test here is not a finding.

**Narrow tests**

None. The diff adds one top-level test, `TestTrimBuildCache`. Its three subtests cover separate behaviours, and the due-time cases are rows of one table.

**Findings**

None.

**Tool calls**

None.

**Throwaway repositories created**

None.
