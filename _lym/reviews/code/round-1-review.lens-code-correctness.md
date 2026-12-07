```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. Each function and branch the diff adds or changes, with the case I ran.

## Function and branch list

- **`dobbyengine.watchRun`, held-stop branch (`runwatch.go:180,204-208`)**: correct for these cases.
  - **Case 1:** `Last` holds a running reading, the child goes awaiting and the hold reads true.
    The function returns `unread`, so `Level` is kept and `Last`, `StatusSeen`, `ChildSeen` and `Owed` stay as they were before the tick.
    On the next tick `written` is true again, the child is read again and the hold is asked again.
    Once the hold ends, the reading still differs from `Last`, so the line is owed.
    Once the arbiter resumes, the reading is running: at `stops` that is no stop, and at `rows` only the new running row is told.
  - **Case 2:** `Last` is nil (first tick or no memory) and the hold reads true.
    It returns `unread` with a nil `Last`, and the next tick reads the run fresh.
  - **Case 3:** the run has landed or the level is off. The function returns before the hold is asked.
  - **Case 4:** a dobby restart. The persisted `Last` is the reading from before the stop, so the stop is asked about again.
- **`dobbyengine.arbiterHoldsStop` (`runwatch.go:275-288`)**: correct.
  - A nil seam holds nothing.
  - A child that was never read, or is running or done, holds nothing, and so does a run with `WaitDied`.
  - A seam error goes through `EpisodeSet.Fail`, which warns at the first failure (`loop.go:525`), and the stop is told.
  - A good read after an error recovers the key.
- **`dobbyengine.arbiterHoldsStop` gate across stop kinds**: not correct. See finding 2.
- **`beamcli.arbiterHoldsChildStop` (`dobbyrunwatch.go:82-108`)**:
  - **Not held, correct:** an error locating the pair returns the error, so the stop is told with a warning.
    A status read error, an absent status, or a state other than blocked or awaiting reads as not held.
  - **Not held, correct:** a status file removed between the read and the stat gives a zero `since`.
    The backstop then has already passed, so the stop is not held.
  - **Not held, correct:** a `HoldReading` error is returned. With the arbiter off, `offSeen` is zero and `StopHold` returns not held.
  - **Diverges from batten:** the status file is rewritten while the child stays awaiting. `since` moves later, so the facts differ from batten's. See finding 1.
  - **Correct:** a park marker left over from an earlier stop is older than the status write, so it is ignored, as batten ignores it.
- **`beamcli.modTimeIfPresent`**: correct for a file that is absent (nil error), present, or fails the stat for another reason.
- **`battenshed.StopHold` export**: the body is unchanged, so batten's behaviour is unchanged.
- **`sheddriver.logArbiterSettled` and the `pendingSettled` rename**: correct.
  - With nothing pending it does nothing; otherwise it clears `pendingSettled` and logs.
  - A refused resume still never reaches it (`attemptHeld && !attemptRefused`).
  - `OrchRecorded` and `Notify` keep their other callers.
- **Drive-test seam edits (`drive_test.go:1094-1099`)**: correct. The fields left are still read: `orchRecorded` by rows 316–746, and `wantNoNotice` by row 576.

## Findings

1. **MEDIUM, design, `internal/beamcli/dobbyrunwatch.go:93`**: a rewrite of the status file during the stop can keep the line withheld long after a hand-on.
   - The run watch takes the stop's start from the status file's current modification time.
     Batten's episode start is the time it first sees the state, and a rewrite in the same state does not move it (`internal/battenshed/notice.go:202-204`).
   - The status file is rewritten in place while the child stays awaiting or blocked:
     - a pause request sets `PauseRequested` (`internal/shedverbs/pause.go:129`);
     - `RecordResumer` sets `PendingBy` on a blocked, failed or awaiting status (`internal/shedengine/goto.go:335-353`).
   - After such a rewrite, the start is later than the driver's park marker and the attempt's `HandOnAt`.
     `StopHold` then ignores both (`internal/battenshed/stophold.go:67,73`) and holds until the backstop.
   - The backstop is the new start plus the timeout plus `noticeReportWait`.
     So a stop the arbiter already handed on, or one past its deadline, stays withheld from the run watch for up to one more full arbiter timeout.
     Batten's own notice is not held in this case, so the two rules disagree on the same facts.

2. **MEDIUM, design, `internal/dobbyengine/runwatch.go:276-279`**: the hold covers stops that are not the child's.
   - The hold is asked whenever the child's reading is halted, whatever else made the reading a stop.
   - Other stops are withheld while the child's stop is held:
     - batten's own state other than running, such as batten failed;
     - a run state of paused, halted, cancelling or cancelled.
   - `watchStop` counts these as stops on their own (`runwatch.go:295-305`).
     The arbiter settles none of them, so their line waits for the child's hold to end, up to the arbiter's timeout plus `noticeReportWait`.
   - The fix is to ask the hold only when the child's halt is the only cause of the stop: batten running and the run state not stopped.

## Tool calls

1. grep for status-file rewrites outside a state change, and for the semantics of `noticeFailures`: the manifest held neither the writers that keep the state nor `EpisodeSet`'s warn rule.
2. Read `shedengine/goto.go` lines 325–360 and `shedverbs/pause.go` lines 110–135: to confirm those writers rewrite a halted or awaiting status in place.

No throwaway repository created.
