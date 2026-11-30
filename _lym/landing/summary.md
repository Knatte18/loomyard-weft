# Name the push lock wait and the driver's network wait as run waits

A run at Finalize sometimes showed no wait on its checklist while it was waiting.
The checklist pane and `lym loom status` read the wait through one hook, `reviewWaitingFor` in `internal/loomcli/reviewstatus.go`, with the same location and status file.
So the two can only disagree when they are read at different moments, and an empty line comes from a wait that writes no record the hook reads.
The parent lock, gate slot, verify and agent-session waits all write such records.
Two waits did not, and this change names both.

## Push lock wait

A landing row's task-branch push that finds the push lock held retries after pauses of 30s, 1m and 2m (`pushRidingOutBusyLock`).
Each try can itself wait up to 30s for the lock, so the whole wait runs to about four and a half minutes, with nothing recorded.

- The retry now writes a record, `push-lock-wait.json` in the loom scratch directory, from the first busy lock until the retry ends (`internal/loomcli/pushlockwait.go`).
  Its start is when the first push began, since that try already waited for the lock.
- The hook reads it after the parent lock wait and before the verify, and renders `<producer>: waiting for the push lock <elapsed>`.
  `lym loom status`'s `waiting` key and the checklist's last line both show it.
- A record whose writer is dead reads as absent, like the parent lock wait record.
- `contracts/specs/loom-status-spec.md` lists the new wait and its form.

## Driver network wait

While the Go driver waits out a network failure before it steps again, the run's status is `failed`.
The checklist's last line then read `failed at <row>, waiting on a resume` or the failure text, though the driver steps again by itself.
The checklist now reads the driver's existing wait record each frame.
While a live driver keeps the record, a blocked or failed run's line reads `waiting <row>: the driver waits out a <class> failure <elapsed>, then steps again`.
A record whose driver is gone, or one that cannot be read, is ignored, so the frame never breaks on it.

## Design decisions

- The sighting that prompted this change came from a binary that dropped a failed wait read and drew `waiting on nothing` for a running run with no wait recorded.
  No trace of that moment was kept, so the fix targets the waits that write no record rather than that one moment.
- GitHub merge retries in Finalize's `mergeOnGitHub` still record no wait.
  They do not fit the push lock record without a new mechanism, so they are left out.
- The driver's network wait is shown on the checklist only.
  `lym loom status` runs its wait hook for a running run alone, and its envelope already carries the failure and the run's state.
- Both records only name a wait: a failed write or removal of the push lock record is logged and changes nothing else.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
