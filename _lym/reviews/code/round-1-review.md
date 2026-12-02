---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/usagelimitwait_test.go#TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut
    summary: No test fails if updateRelaunchRecord empties the held ended waits on a failed write, since the new test runs no failing write while the held list is non-empty.
    fix: "In TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut, after run.finishUsageLimitWait() and before the os.Chmod(run.runDir, 0o755) call, add a failing write while the directory is still 0o555: `if _, err := run.updateRelaunchRecord(func(rs *RunState) { rs.RelaunchingAt = \"marked\" }); err == nil { t.Fatal(\"updateRelaunchRecord() on a read-only run directory succeeded; want an error\") }`. Keep the later successful write and its assertions unchanged. Unverified: that the test then fails when the clear at internal/shuttleengine/stop.go:97-99 is moved to run on every return; confirm by mutating it once locally."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/stop.go#updateRelaunchRecord
    summary: On a record a stop made terminal, updateRelaunchRecord (and Stop) reload run.state from disk without the held ended wait, so finalize's whole-state save writes the terminal record without it and the record never takes the wait.
    fix: "In updateRelaunchRecord's terminal branch (stop.go:86-89), after `run.state = rs` and before `return rs, errLeaveRunRecord`, call `run.foldUnrecordedUsageWaits(&run.state)` so the handle's copy keeps the wait for finalize's saveState; the returned rs stays unchanged, so the file is left as it is. In Stop (stop.go:49-61), call `run.foldUnrecordedUsageWaits(&rs)` before setting rs.Outcome, and after the update succeeds set `run.unrecordedUsageWaits = nil` while recordMu is still held. foldUnrecordedUsageWaits is an unexported method of the same package and already requires recordMu, which both sites hold."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/run.go:460
    summary: The new field doc says the next record write that succeeds carries and empties unrecordedUsageWaits, but only a successful updateRelaunchRecord on a non-terminal record does; whole-state saves and Stop succeed without emptying it.
    fix: "Replace `// The next record write that succeeds carries them, and empties it.` at internal/shuttleengine/run.go:460 with `// The next relaunch-record write that succeeds carries them, and empties it.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Design decisions claim that the handle's copy holds the ended wait whenever the held list is non-empty is false after Stop or a terminal updateRelaunchRecord, both of which reload run.state from disk without it.
    fix: "In _lym/landing/summary.md under ## Design decisions, reword the whole-state-saves bullet so it holds as the code stands: whole-state saves need no fold because a failed relaunch-record write restores the handle's copy, which already holds the ended wait. If F2 is applied, add that a stop's reload folds the held waits back into the handle's copy; if F2 is not applied, state that a run a stop ended keeps the wait out of its record."
---

### [MEDIUM] The held-wait keep across a failed write has no test

**Location:** `internal/shuttleengine/usagelimitwait_test.go#TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut`

**Issue:** The diff moves the clear of `unrecordedUsageWaits` into `updateRelaunchRecord` and runs it only after a successful, non-terminal write (`stop.go:95-99`).
`finishUsageLimitWait` fills the held list only after its own write failed (`usagelimitwait.go:147-150`), so in the new test both failing writes run while the held list is empty.
A mutation that empties the list on every return passes every test, yet it loses the wait from the record for good, the data loss the board entry's idea guards against.

### [LOW] A stop's reload drops the held wait from the handle's copy

**Location:** `internal/shuttleengine/stop.go#updateRelaunchRecord`

**Issue:** The terminal branch sets `run.state = rs` from disk and returns `errLeaveRunRecord`; `Stop` reloads the same way and writes without folding.
The held list stays non-empty, so `observePause` still counts the wait, but `finalize` (`wait.go:2072-2078`) saves `run.state` without it.
`Runner.UsageLimitWaitWithin` readers such as `dobbyengine/tidy.go:53` then undercount the wait of a stopped run.
The behaviour predates the diff; it is the one remaining path where the record never takes a held wait.

### [LOW] The field doc overstates which writes empty the held list

**Location:** `internal/shuttleengine/run.go:460`

**Issue:** `markStarted`, `notifyHeld`, `setAPIContinued`, `finalize`, `typePendingPrompt` and `Stop` all write the record successfully without emptying `unrecordedUsageWaits`.
Only `updateRelaunchRecord` does.

### [LOW] The change description's whole-state-save claim does not hold after a stop

**Location:** `_lym/landing/summary.md`

**Issue:** The claim rests on the handle's copy always holding the ended wait while the held list is non-empty.
`stop.go:51-53` and `stop.go:83-85` reload the copy from a record that lacks the wait and leave the held list as it is.

## Focus settled

- `updateRelaunchRecord` clearing: a failed read or write keeps the held list and restores `run.state`; `!found` folds idempotently over a copy that already holds the wait and clears; the terminal path keeps the held list but drops the wait from the copy (F2).
- Other writers: whole-state saves write `run.state`, which holds the ended wait after a failed relaunch-record write, so they cannot drop it; `typePendingPrompt` saves the disk copy, which drops nothing already on disk and leaves `run.state` and the held list intact. `Stop` is the exception (F2).
- `beginUsageLimitWait` and `finishUsageLimitWait`: the dropped `stopped` handling matches the old code, which also skipped the clear when stopped; the failure branch retakes `recordMu` after `updateRelaunchRecord` released it, so it cannot deadlock.
- The new test fails on the code before the fix, since the relaunch-mark write reloads a record with no wait; its skip guard probes writability after the chmod and is sound under root; it pins record content, which `TestRun_ObservePause_CountsAnEndedUsageLimitWaitTheRecordNeverTook` (deadline only) does not, so it duplicates nothing. Its gap is F1.
- The `Root-Cause:` trailer on 0d216d977 names the defect the diff removes: `updateRelaunchRecord` wrote without folding the held waits.

## Rejected

- Merge danger `two-way`: the diff changes no record shape or config meaning; `UsageLimitWaits` already exists in `run.json`, so the call holds.
