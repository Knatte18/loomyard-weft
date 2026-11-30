# loom: name the push lock wait and the driver's network wait

Two waits left a run looking idle:

- A landing row's task-branch push that found the push lock busy retried after pauses and recorded no wait.
- The checklist pane did not read the Go driver's network wait, so a blocked or failed run whose driver was
  about to step again by itself showed its activity wait or "waiting on a resume".

Both are now named:

- `lym loom status` and the checklist show `<row>: waiting for the push lock <elapsed>` while the push retries.
- The checklist shows `waiting <row>: the driver waits out a <class> failure <elapsed>, then steps again`
  for a blocked or failed run whose live driver has a standing wait record.

This is not shown to fix the observed "waiting on nothing" sighting.
That case could not be traced.
These are gaps found in how waits are named: the push retry recorded no wait,
and the checklist did not name the driver's recorded wait.
GitHub merge retries are not covered.

## Design decisions

- The push wait is a new record, `push-lock-wait.json`, in the run's loom scratch directory (`internal/loomcli/pushlockwait.go`).
  `pushRidingOutBusyLock` writes it at the first busy lock and removes it when the retry ends.
  A record whose writer is dead is ignored.
  A failure to write or remove it is logged and does not affect the push.
- The elapsed time counts from the start of the first push, since that attempt already waited for the lock.
  Nothing is shown while that first attempt is still waiting.
- In the `waiting` order the push lock wait comes after the parent lock wait and before a verify.
- The push lock wait does not count as agent activity, unlike a parent lock wait.
  Its retries are bounded, while a parent lock wait is not.
- The driver's wait record was already reported by `lym loom status`, so only the checklist changes for it.
  There it takes precedence over the activity wait, and a record whose driver is gone or that cannot be read is ignored.
  Paused and awaiting runs keep their own lines.
- `contracts/specs/loom-status-spec.md` now lists the push lock wait,
  and states that a live driver's network wait puts `waiting` in the envelope in any state.

## To check by hand

- The checklist poll's reading of the driver's wait record (`readChecklistDriveWait` in `internal/loomcli/checklist.go`)
  was found to be untested.
  `TestChecklistPoll_WaitLineKeepsTheNoteText` now has rows for a live driver, a gone driver and an unreadable record;
  check that they cover it.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
