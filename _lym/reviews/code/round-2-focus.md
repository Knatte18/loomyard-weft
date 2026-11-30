---
round: 2
focus:
  - "internal/loomcli/checklist_test.go and the checklist poll (`checklistPoll`, `readChecklistDriveWait`): do tests drive the poll with a DriveWait record on disk for a live driver, a gone driver and an unreadable record, and would each fail if the record path, the hand-off to rendering or the gone-driver filter broke?"
  - "internal/loomcli/reviewstatus_test.go and `reviewWaitingFor`: does a test reach the push lock wait through the built Waiting hook and pin its place behind the parent lock wait and ahead of a live verify, as contracts/specs/loom-status-spec.md states the order?"
  - "internal/loomcli/landingdeps_test.go#TestPushRidingOutBusyLock: would the test fail if the push lock record dated from the first busy lock instead of the start of the first push?"
  - "_lym/landing/summary.md: check its claims against the code, in particular where the driver's network wait is shown (compare `loomStatusExtras` in internal/loomcli/arm.go) and the quoted total length of the push lock wait (compare the attempts, `fabriclayout.StatusPushLockWait` and the pauses in `pushRidingOutBusyLock`)."
  - "contracts/specs/loom-status-spec.md: does every passage about the Waiting note, its source list included, name the wait records the code reads and the values the code writes?"
---
