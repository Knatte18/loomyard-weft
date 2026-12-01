```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F15 fix (`endOrAppendUsageLimitWait`, `finishUsageLimitWait`, and the new read-only-directory row) through the correctness lens.

**Findings**

1. **LOW** — `endOrAppendUsageLimitWait` in `internal/shuttleengine/usagelimitwait.go`: the in-memory fallback can end an already-ended wait.
   - Input: `waits` holds a wait at the offset with `Ended` true, and `finishUsageLimitWait` runs for it.
   - `endOrAppendUsageLimitWait` finds the offset and calls `endUsageLimitWait`, which skips an ended wait. The wait keeps its first end time, and no duplicate is appended.
   - That is correct, and it needs no change.
   - No other input I ran gave a wrong result.

Walk-through of each input:
- **Record write succeeds, record holds the wait at the offset:** the closure ends it at `now`, the same as before.
- **Record write succeeds, record lacks the wait:** the closure appends `ended`, which is the F15 case where the begin write failed but the end write works.
- **Both writes fail:**
  - `updateRelaunchRecord` restores `run.state` to `previous`, so `run.state` lacks the wait.
  - The fallback then appends `ended` under `recordMu`.
  - `observePause` sees an ended interval from `Start` to `now` in `run.state`, so the deadline keeps the exclusion.
  - The wait is never in `run.state` as unended, so the "recorded" check in `observePause` stays consistent.
- **Terminal record (`stopped` true, `err` nil):** `updateRelaunchRecord` returns no error, so the closure does not run and nothing is appended. A stopped run no longer needs the deadline.
- **`HoldAtUsageLimit`:** it uses its own `endUsageLimitWait` through `updateUsageLimitWaits`, never `finishUsageLimitWait`, so it is untouched.
- **Callers of `finishUsageLimitWait`:** `advanceUsageLimitWait` and `endUsageLimitWaitAtTurnStart` use only the returned duration, which is unchanged.

**Test check (`AWaitTheRecordNeverTookStillCountsForTheRunsDeadlineOnceItEnds`):**
- The fixer's own red-check shows it fails with the append removed: outcome `timeout`.
- The first version of the row passed with the defect in place, because the re-send's reaction wrote the output file. The final version writes the output at sleep 335, so the deadline decides the run until then. The fixer re-ran it red after that change.
- One weakness, which I judge not a defect: the step's sleep number 335 and the roughly 1s tick are assumptions, as in the existing pause row at sleep 310.
- Harness change: on a missing record it falls back to `h.run.state`, and only for `readOnlyRunDir` rows. The other rows are unaffected.
- The row's `check` asserts `Outcome` and the single re-send only. It does not assert the recorded waits, which is fine because the record is not on disk in this row.

No findings of `MEDIUM` or higher.

Further tool calls: none. My context already held every file and the red-check results.
