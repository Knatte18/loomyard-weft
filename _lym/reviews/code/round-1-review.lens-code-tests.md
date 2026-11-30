```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. `pushRidingOutBusyLock` writes the record from the first busy lock, keeps it through every pause and removes it on every exit. Pinned by `TestPushRidingOutBusyLock`: its `sleep` reads the record during each pause, and a stat after the retry checks that the record is gone. The rows are `LandsAfterABusyLock`, `OtherFailureAfterABusyLock` and `BusyThroughEveryPause`.
2. `pushRidingOutBusyLock` writes no record when the first push is not busy. Only partly pinned: `LandsAtOnce` and `OtherFailureEndsAtOnce` check that nothing is left afterwards, not that nothing was written. The record would only ever stand for a moment, so I raise no finding.
3. `pushRidingOutBusyLock` dates the record from the start of the first push, not from the first busy lock. Not pinned: the `now` stub returns the same constant on every call (see finding 3).
4. `pushLockWaiting` renders the note and its steady form for a live record. Pinned by `TestPushLockWaiting`, row "live record names the push lock and elapsed time".
5. `pushLockWaiting` falls through for an absent record or a dead writer, and returns an error for an unreadable record. Pinned by `TestPushLockWaiting`, rows "absent record falls through", "dead writer falls through" and "unreadable record is an error".
6. `reviewWaitingFor` chains the hooks as gate, parent lock, push lock, verify, shuttle. No test (finding 2). The only test that calls it, `TestSpecFor_WaitingHookNilWithoutLocation`, covers the nil location alone.
7. `PushTask` hands the retry `pushLockWaitPath(l)`, the path the hook reads. No test, and none is planned (part of finding 2).
8. In `checklistWaitLine`, a blocked or failed run whose driver waits names that wait, ahead of the activity wait. Pinned by `TestRenderChecklist`, row "a failed run whose driver waits out a network failure names that wait". `StateBlocked` shares the same case clause, so no separate row is needed.
9. The checklist poll reads the `DriveWait` record and the driver lock each frame. `readChecklistDriveWait` drops the wait when no record stands, when the driver is gone, or when the record or lock cannot be read. No test (finding 1). `TestChecklistPoll_WaitLineKeepsTheNoteText` writes no drive record and no failed status, and no test calls `readChecklistDriveWait`.
10. The status spec's prose: exempt.

**Findings**

1. MEDIUM, design. Location: `internal/loomcli/checklist.go:199-217` (`checklistPoll`, `readChecklistDriveWait`).
   - Summary: the checklist poll's reading of the `DriveWait` record has no coverage, in any of its three cases: a standing record with the driver lock held, a standing record with the driver gone, and an unreadable record. The focus asks for exactly these.
   - Effect: the poll could pass a nil drive wait, the wrong path, or skip the `driverGone` filter, and every test would still pass. A stale record would then show "the driver waits out…" for a dead driver.
   - Evidence: `checklist_test.go:1322-1370`, where `TestChecklistPoll_WaitLineKeepsTheNoteText` writes only a status and has only Running and Done rows. A grep of `internal/loomcli/*_test.go` finds no `readChecklistDriveWait` call.
   - Fix: add rows to `TestChecklistPoll_WaitLineKeepsTheNoteText` for a failed status:
     - a record at `shedrun.DriveWaitRecord` with `shedrun.DriverLock` held, which should give the drive line;
     - the same record with the lock free, which should give `failed at Build, waiting on a resume`;
     - an undecodable record, which should give the resume line too.
2. LOW, design. Location: `internal/loomcli/reviewstatus.go:233-234` (`reviewWaitingFor`).
   - Summary: no test reaches the push lock record through `reviewWaitingFor`, so neither the new link nor its order behind the parent lock wait and ahead of the verify is pinned. The writer's path, `PushTask` passing `pushLockWaitPath(l)` at `landingdeps.go:554`, is not pinned either.
   - Effect: dropping the link, or swapping it with the verify, passes every test.
   - Evidence: in `reviewstatus_test.go`, `TestSpecFor_WaitingHookNilWithoutLocation` (line 585) is the only test that calls it. `TestPushLockWaiting` drives the hook alone, with a stub `next`.
   - Fix: one test that builds `reviewWaitingFor` over a temp location and writes a live push lock record with `writePushLockWait(pushLockWaitPath(loc), …)`. It asserts the push lock note, then adds a live parent lock record and asserts that the parent lock note wins.
3. LOW, design. Location: `internal/loomcli/landingdeps_test.go:518,530` (`TestPushRidingOutBusyLock`).
   - Summary: the `now` stub returns the same `started` on every call. The documented rule, that the record dates from the start of the first push rather than the first busy lock, is never checked.
   - Effect: moving `now()` after the first `push()`, or into `writePushLockWait`, still passes.
   - Fix: make the stub advance on each call, or have the first `push` call advance a fake clock, and assert `Started` equals the value from before the first push.

**Tool calls**

- grep of `internal/loomcli/*_test.go` for `reviewWaitingFor`, `checklistPoll`, `readChecklistDriveWait`, `DriveWaitRecord` and the push lock names: the manifest did not say which tests reach the wiring.
- Read of `checklist_test.go` lines 1290-1400, plus a list of the `Test` functions in `reviewstatus_test.go`: needed to read the checklist poll test's rows and confirm no `reviewWaitingFor` composition test exists. The manifest did not include either.
