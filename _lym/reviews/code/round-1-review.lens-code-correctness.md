```yaml
lens: code-correctness
outcome: reported
```

Fork task: the code-correctness lens over the diff's added and changed functions.

**Cases run, per function or branch**

- `pushRidingOutBusyLock` (`internal/loomcli/landingdeps.go:648-665`):
  - The first push returns nil: it returns nil and writes no record. Correct.
  - The first push returns another error: it returns that error and writes no record. Correct.
  - Busy, then nil: the record is written with `started`, the pause is slept and nil is returned. The deferred remove clears the record. Correct.
  - Busy, then another error: it returns that error, and the record is removed. Correct.
  - Busy on every try: it returns the last busy error, and the record is removed. Correct.
  - `pauses` empty with a busy first push: the record is written, then removed at once, and the busy error is returned. Correct and harmless.
  - The write fails, for example an unwritable scratch directory: the failure is logged, the retry goes on, and removing an absent file is ignored. Correct.
  - `push` panics: the defer still removes the record. Correct.
  - The step is killed in a pause: the record stays. Readers judge its writer with `ProcessAlive(pid, start_time)` and read it as absent once the process is gone. A resumed step overwrites it on its next busy lock. Correct.
  - A later attempt takes the lock and runs git: the record still stands while git pushes, so the note says "waiting for the push lock" during a push that already holds the lock. Finding 1.
- `writePushLockWait`, `removePushLockWait`, `readPushLockWait` (`internal/loomcli/pushlockwait.go`):
  - The loom scratch directory is absent at read: `state.ReadJSON` tolerates the `ErrNotExist` from the read-lock open, and the file reads as not found, so status does not error. Correct.
  - The record holds `{`: the error is returned. Correct.
  - The writer is dead: the record reads as absent. Correct.
  - `proc.StartTime` fails at write and leaves `start_time` empty: `ProcessAlive` sees a mismatch, so the wait never shows. `parentlock.NewWait` has the same edge, so this is not new.
- `pushLockWaiting` (`internal/loomcli/reviewstatus.go:200-213`):
  - Found: the note is `<producer>: waiting for the push lock 3m`, and the steady form carries `<elapsed>`. Correct.
  - Not found: it falls through to `next`. Correct.
  - Read error: the error is returned, the same as `parentLockWaiting`. Correct.
- `reviewWaitingFor` chain (`reviewstatus.go:232-235`): the order is gate, then parent lock, then push lock, then verify, then shuttle. When a gate wait stands, the push lock note is appended after `; `. Correct.
- `readChecklistDriveWait` (`internal/loomcli/checklist.go:211-217`):
  - No record: nil.
  - The driver lock is free while the record stands: `driverGone`, so nil.
  - The lock probe or the record read errors: nil.
  - The lock directory is absent: it reads as free, and with no record standing the result is nil.

  All correct. The shared try-lock probe on every frame cannot make a starting driver refuse, because `DriveVerb` takes the lock with `AcquireWriteLockWithin(..., lock.ProbeGrace)` (`internal/sheddriver/drive.go:590`).
- `checklistWaitLine`, blocked or failed run (`checklist.go:870-878`):
  - With `driveWait` set: it renders `waiting <producer>: the driver waits out a <class> failure <elapsed>, then steps again`. Correct.
  - With `driveWait` nil: the old lines are unchanged. Correct.
  - A running re-step while the record stands: the running branch ignores `driveWait` and shows the hook's note. Correct.
  - Paused or awaiting with a record standing: `driveWait` is ignored and the old lines apply. Correct.
  - A failed stop of another class while the driver has not yet removed its record: the network-wait line shows for that window only, and it is transient. Not filed.
- `checklistPoll` (`checklist.go:155-205`): the drive wait is read every frame whatever the state, and it is used only on the blocked or failed branch. Correct.

**Findings**

1. LOW, design, `internal/loomcli/landingdeps.go:654-662`. The push lock wait record stands through each retried push, including the attempt that has taken the lock and is running git. For that time, status and the checklist say `waiting for the push lock` while the run is pushing. Evidence: the record is written once at `landingdeps.go:654` and removed only by the defer at `:655`. `pairteardown.PushRun` takes the lock (`LockWait: fabriclayout.StatusPushLockWait`) and then pushes within the same `push()` call at `landingdeps.go:552`.

**Tool calls**

1. `state.ReadJSON`, `mkdirParents` and the lock read acquisitions: to check how the read behaves when the scratch directory is absent; the manifest held only `WriteJSON`.
2. `DriverLock` callers and `parentlock.ProcessAlive`: to check the liveness rule for an empty start time, which the manifest lacked.
3. The driver lock acquisition in `drivewiring.go`: to check whether the checklist's per-frame probe can race a starting driver.
4. The lock call in `DriveVerb`: to confirm it waits `ProbeGrace` rather than refusing at once.
