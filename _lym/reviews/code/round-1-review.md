---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/checklist_test.go#TestChecklistPoll_WaitLineKeepsTheNoteText
    summary: "The checklist poll's new reading of the driver's DriveWait record (`readChecklistDriveWait` in `checklistPoll`) has no test: a standing record with a live driver, a record whose driver is gone, and an unreadable record all go unpinned."
    fix: "In `TestChecklistPoll_WaitLineKeepsTheNoteText` (internal/loomcli/checklist_test.go), add a `drive` setup to the table and three rows over a failed status at `Build`. Row 1 writes `sheddriver.DriveWait{Producer: \"Build\", Class: \"git-transport\", Since: <now minus a few minutes>}` with `state.WriteJSON(shedrun.DriveWaitRecord(location, shedrun.SelfRunID), <that path>+\".lock\", wait)` and holds `lock.AcquireWriteLock(shedrun.DriverLock(location, shedrun.SelfRunID))` for the frame, releasing it in `t.Cleanup`; it expects a wait line opening `waiting Build: the driver waits out a git-transport failure`. Row 2 writes the same record with no lock held and expects `failed at Build, waiting on a resume`. Row 3 writes `{` at the record path with the lock held and expects `failed at Build, waiting on a resume`. Since the elapsed part depends on the real clock, compare row 1 with a prefix check or a Since far enough back to render a stable unit. Unverified: that `lock.AcquireWriteLock` creates the lock's parent directory; if it does not, `os.MkdirAll` the directory first, as the test already does for the status lock."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:35
    summary: "The change description says the driver's network wait is shown on the checklist only, but `lym loom status` already carries a live driver's DriveWait under `waiting` through `loomStatusExtras` (internal/loomcli/arm.go:755-762)."
    fix: "Replace the two lines at _lym/landing/summary.md:35-36 with: \"The checklist names the driver's network wait for a blocked or failed run. `lym loom status` already reports a live driver's wait record under `waiting` through its status extras, so its Waiting hook is left as is.\""
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:12
    summary: "The change description puts the push lock wait at about four and a half minutes, but four attempts of up to 30s each (`fabriclayout.StatusPushLockWait`) plus pauses of 30s, 1m and 2m add up to about five and a half."
    fix: "At _lym/landing/summary.md:12, change \"so the whole wait runs to about four and a half minutes\" to \"so the whole wait runs to about five and a half minutes\". Commit 002b333a6's message quotes the same figure; leave history alone."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/reviewstatus_test.go#TestPushLockWaiting
    summary: "No test reaches the push lock record through `reviewWaitingFor`, so neither the new link nor its place behind the parent lock wait is pinned; dropping the link or reordering it passes every test."
    fix: "Add a tier0 test in internal/loomcli/reviewstatus_test.go that builds `reviewWaitingFor(&lymcwd.Location{HubPath: t.TempDir(), WorktreeName: \"wt\", AnchorRel: \".\"})`. It calls `writePushLockWait(pushLockWaitPath(loc), time.Now().Add(-3*time.Minute))` and asserts the hook's note for `shedengine.Status{CurrentProducer: \"Finalize\"}` reads `Finalize: waiting for the push lock 3m`. It then writes `parentlock.WriteWait(parentlock.WaitRecordPath(loomengine.LoomScratchDir(loc)), parentlock.NewWait(\"main\", \"other\"))` and asserts the note now opens `Finalize: waiting for the parent lock on main held by other`. Unverified: that `hubgeom.GateSlots(loc)`, called when the hook is built, does no I/O that fails on a bare temp location; if it does, fold the assertions into an existing test that already builds `reviewWaitingFor` over a real location."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/landingdeps_test.go#TestPushRidingOutBusyLock
    summary: "The `now` stub returns the same time on every call, so the documented rule that the record dates from the start of the first push, not the first busy lock, is never checked."
    fix: "In `TestPushRidingOutBusyLock`, replace the `now` stub with one that returns `started` on its first call and `started.Add(time.Hour)` on every later call, keeping the existing assertion that the record read during each pause has `Started` equal to `started`. A change that calls `now()` after the first push then fails."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:188
    summary: "The spec's list of the note's sources names the parent lock wait record but not the new push lock wait record."
    fix: "At contracts/specs/loom-status-spec.md:188, change \"the markers, the wait records, the parent lock wait record and the round store\" to \"the markers, the wait records, the parent lock and push lock wait records and the round store\"."
---

### [MEDIUM] The checklist's DriveWait reading is untested

**Location:** `internal/loomcli/checklist_test.go#TestChecklistPoll_WaitLineKeepsTheNoteText`

**Issue:** `checklistPoll` now reads `shedrun.DriveWaitRecord` and probes `shedrun.DriverLock` every frame through `readChecklistDriveWait`, which drops a record whose driver is gone or which cannot be read.
`TestRenderChecklist` pins only the rendering from a ready `*sheddriver.DriveWait`.
No test drives the poll with a record on disk, so a wrong path, a nil hand-off or a lost `driverGone` filter would pass, and a stale record would then show the driver's wait for a dead driver.

### [LOW] The change description says the network wait shows on the checklist only

**Location:** `_lym/landing/summary.md:35`

**Issue:** `loomStatusExtras` (`internal/loomcli/arm.go:755-762`) already puts a live driver's `DriveWait` under the status envelope's `waiting` key.
The description's design decision says the opposite, and its reason, that the envelope carries only the failure and the state, is wrong.

### [LOW] The push lock wait's quoted length is short by a minute

**Location:** `_lym/landing/summary.md:12`

**Issue:** `pushRidingOutBusyLock` makes up to four attempts, each waiting up to `fabriclayout.StatusPushLockWait` (30s) for the lock, with pauses of 30s, 1m and 2m between them: 2m plus 3m30s, about five and a half minutes, not four and a half.

### [LOW] The Waiting hook's new link is unpinned

**Location:** `internal/loomcli/reviewstatus_test.go#TestPushLockWaiting`

**Issue:** `TestPushLockWaiting` drives `pushLockWaiting` alone with a stub `next`.
The only test that calls `reviewWaitingFor` covers its nil location.
The order the spec states (parent lock, then push lock, then verify) is therefore held by no test.

### [LOW] The record's start time rule is not checked

**Location:** `internal/loomcli/landingdeps_test.go#TestPushRidingOutBusyLock`

**Issue:** The doc comment and the spec say the wait dates from the first push's start, since that attempt already waited for the lock.
With a constant clock, moving the `now()` call after the first push would still pass.

### [NIT] The spec's list of note sources misses the push lock record

**Location:** `contracts/specs/loom-status-spec.md:188`

**Issue:** The sentence names the parent lock wait record explicitly, so leaving out the new push lock wait record makes the list read as complete when it is not.

## Rejected

- Activity readers (lens:code-affected-set, LOW): `agentActivityFor` and battencli's `readAgentActivity` read a live parent lock wait as activity, but not a push lock wait. The decision record asks only for status and the checklist to name the wait. The push lock wait lasts at most about five and a half minutes, against a default `loom.step_idle_timeout_min` of 60 and a parent lock wait that has no bound. So neither reader has to see the push lock wait, and widening them is scope the record does not grant.
- Record standing through the attempt that takes the lock (lens:code-correctness, LOW): the record stands for a second or two while the successful attempt runs git. Narrowing it would need a hook inside `pairteardown.PushRun`'s lock acquisition, a new mechanism outside loomcli for a display-only note. The first attempt's unrecorded 30s is the matching bound on the other side.

Focus items settled:
- The record's write, start time and removal hold on every exit. A killed step leaves a record whose dead writer readers ignore, and a resumed step rewrites it.
- `PushTask` is the one task-branch push that rides out a busy lock, and it serves both Finalize and PR-Review.
- The chain order matches `loom-status-spec.md`, a gate wait included.
- The checklist's drive-wait line shows only for a blocked or failed run with a live driver. It shows neither for a stale record, a paused or awaiting run, nor a gone driver.
- The Merge danger call, two-way with blast radius `loomcli`, holds: the diff adds a new cache record in `.lym` and changes no existing format.
