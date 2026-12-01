```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal as carried out, looking for cases where it is wrong or breaks something.

**Findings**

1. **MEDIUM: moving the rerun rows to `tier1`** (`farmroute_test.go` to `farmroute_integration_linux_test.go`, `farmattempt_test.go` to `farmattempt_integration_linux_test.go`).
   The proposal contradicts the decision record's Verify line for D17: "a `tier0` test pins that a farm attempt with the low-free-space flag or a runner crash is rerun once locally under a local lease, against an untracked-file listing taken after the farm attempt, and that the rerun is the call's only one."
   No `tier0` test pins any of that now; the only remaining `tier0` rerun test is `TestFarmRerunCauseOfASlicePressureStop`.
   It follows from the Constraints line and the `PATTERN` entry the proposal rests on, so the fix likely stands, but the report should name the departure, or `farmRerunCause` should get `tier0` rows for no-verdict and crash.

2. **MEDIUM: process-cap row removed from `TestRunFarmAttempt`.**
   The proposal allows removal only for "a case with no real route", and this case had one: the 1100-`sleep` command.
   The 9626 MB kill came from the first run, where all attempt rows ran in parallel with cold Go builds, so it does not attribute the memory to this row.
   The rows were made sequential in the same edit that removed it, and the row was never tried that way.
   `ProcessCap: result.ProcessCap` in `runFarmAttempt` now has no test.
   The `Loosened-Check` trailer's cause ("killed at 9626 MB ... with that row among parallel farm rows") does not measure this row.
   Restore it in the sequential table and measure, or state that it was not retried.

3. **LOW: slice-pressure path after the row removals** (`farmattempt.go`, `farmroute.go`).
   Two lines now have no test: the `SlicePressure: kill.SlicePressure` copy in `runFarmAttempt` (the memory-guard row asserts only `!slicePressure`, so dropping the field passes), and `retried.pressureStop = pressured && stoppedOnSlicePressure(retried)` in `rerunAfterFarm`.
   The route test asserts only that `pressureStop` is false.
   The report should name both as uncovered.

4. **LOW: Linux-only coverage of caller-side logic.**
   The attempt and route rows were cross-platform `tier0` tests of the caller's code (`runFarmAttempt`, `runFarm`).
   They are now `_linux` files because the farm server is Linux-only, so nothing on Windows covers the caller's fallback, no-verdict or rerun handling.

5. **LOW: `Loosened-Check: TestSocket` trailer** (commit `71413204a`).
   It says a socket path past the limit no longer asserts a granted lease "beside one another", which is garbled.
   `ASocketPathPastTheLimit...` still asserts the farm held and the socket cause, as before; only the replaced-socket-file row changed from a granted lease to a refusal.
   A later commit can carry a corrected line.

Tool calls: none.
