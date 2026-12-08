---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "hubgeom.ParentOf is again the one exported resolver: ParentOfRecorded is gone from internal/hubgeom/parentof.go and no caller names it. DobbyParents.Of takes its answer from ParentOf alone and reads fabricengine.ReadOriginFor only to decide how long to keep it. It keeps the answer in known only when the record stands on both the read before ParentOf and the read after it, so a record that appears or goes between them is kept only as board-decided. The second read, beyond the proposed fix, closes the teardown race the fixer named."
  - id: F2
    status: resolved
    answer: "TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick now reads deps.Tasks() for m before and after deps.TickStarts(). deps.Tasks goes through battencli.DobbyTasks, readTaskPlacement and parents.Of on the same parents instance that TickStarts forgets (internal/beamcli/dobbydeps.go). Without ForgetBoardAnswers the board-decided prime answer stays cached, and the post-tick assertion that m reads b fails."
  - id: F3
    status: resolved
    answer: "firstPassExited sends exit 82 with no status file to its own case. That case records no Refusal and calls neither refusedStart nor a notice, so the entry's 'never mails the orch' holds. The backoff through nextStartTry is a sound departure from the proposal: startReady checks no driver lock before it spawns, so without the backoff a pass was spawned every tick. TestStartReady_RefusalsAndBackoff's DriverLiveBacksOff row pins no notice, no refusal, one pass and a pending NextTry."
  - id: F4
    status: resolved
    answer: "docs/overview.md now says a stop of batten's own is told only once its live batten driver lets go of the run, unless a pause or a cancel covers it. That matches driverSettles in internal/dobbyengine/runwatch.go: DriverLockHeld, a state other than running, not Covered and no CancelMarker."
---

All four prior findings are resolved, and none of the changed hunks has a BLOCKING defect.
`go vet` passes on `internal/dobbyengine`, `internal/battencli`, `internal/beamcli` and `internal/sheddriver`.

The focus entries:

- `DobbyParents.Of` takes its parent from `hubgeom.ParentOf` alone, as PATTERN-owner-machine requires.
  The origin-record reads before and after the call only decide whether the answer is kept for good or until `ForgetBoardAnswers`.
  A record that appears between the reads lands in `boardDecided`.
- If `TickStarts` stopped calling `ForgetBoardAnswers`, the tier-1 test's post-tick assertion would fail.
- `firstPassExited` treats exit 82 with no status file as no refused start and sends the orch nothing.
  It does back off, against the focus entry's "no backoff" wording.
  My verdict is that the backoff is correct, for the reason under F3's answer above.
- The overview's run-watch paragraph matches `driverSettles`.

## Rejected

- `lym beam status` lists a task in the driver-live backoff as "a refused start (), retry in N".
  The cause is `internal/battencli/overviewdobby.go:177`, which renders any pending `NextTry` as a refused start with the empty `Refusal` text.
  It shows only until the other driver writes the run's status and the task becomes a run.
  It is a LOW display defect, and this incremental round raises new findings only at BLOCKING, so it is noted here and not raised.
- The start record the driver-live backoff writes stays in the dobby's state after the other driver claims the task.
  Nothing clears a `Starts` entry for a task that becomes a run, and a refused start followed by a hand run leaves its entry the same way already.
  It changes no behaviour, so it is not raised.
