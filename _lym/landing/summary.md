# orch stop keeps the orch run directory until its resume

`lym orch stop`, and `lym beam stop` through it, removed the orch strand and left the orch run's `run.json` reading `running`.
The orphan sweep keeps a run directory with a gone strand past the age guard when a stop recorded the run as interrupted,
or while a relaunch holds it, and this record was neither, so any other start in the worktree could remove it.
When such a sweep did remove it, the next `lym beam start` resumed the orch session without the record that names its account,
and picked an account afresh.

## What changes

- `stopOrch` (`internal/orchcli/stop.go`) first records the orch run as stopped and interrupted, then removes the strand as before.
  The sweep's keep for a stopped run that a later start may resume now spares the directory until the resume reads it.
- `Runner.RecordInterruptedStop` (`internal/shuttleengine/stop.go`) is the new shuttle entry for this.
  It writes the same stop record `StopStrand` writes, with `interrupted` set, and leaves the strand to its caller.
  `stopRecorded` is split into `recordStop` and the strand removal, so both paths share one record write.
- A start whose spec names `ResumeRunDir` now sets that run aside once the resumed session is up.
  The session runs on in the new run, so the old record no longer offers it to a later start, and a later sweep may remove its directory.

## Design decisions

- A failed record, including a failed search for the run, is logged and the stop still removes the strand.
  Taking the orch down matters more than keeping the directory, and the failure costs only the account choice on resume.
- The stop is recorded whenever orch state names a strand, whether or not reed still tracks it.
  A record already terminal keeps its outcome, so a second stop changes nothing.
- Without setting the resumed run aside, each stop and resume would leave one kept directory behind.
  It applies to every `Runner.Start` and `Runner.StartSession` that names `ResumeRunDir`, not only the orch's,
  so PR-Review and sampler resumes are covered too.
  The relaunch paths that set `ResumeRunDir` to their own run directory do not go through these and are unaffected.
- When a resume the caller asked for, such as the orch's, does not come up, the stopped record stays as it was,
  so its directory is kept for another attempt.
  A start after a stop that launches fresh because this machine holds no transcript of the session also leaves it,
  and the sweep keeps that directory until something sets the run aside.
- The orch's interrupted record does not trigger shuttle's crash resume on a fresh orch launch:
  crash resume needs the same output files, and each orch launch names a timestamped sentinel of its own.

## Tests

- `TestRecordInterruptedStop_RecordsTheStopAndLeavesTheStrand` pins the record (`stopped`, interrupted, no strand removal)
  and that a guid with no run record is no error.
  The sweep's keep of such a record is covered by the existing `TestSweepOrphans_AgeGuardAndLiveGuid`.
- `TestStop` in `internal/orchcli` pins that the record comes before the removal, and that a failed record still removes the strand.
- `TestWiredRenewal_MovesARunRecordedOnTheDefaultAccount` also asserts that the wired orch sets the recorder.
- `TestRunner_Start_SweepKeepsTheResumedRunDir` also asserts that the resumed run is set aside.
- The `internal/orchcli` integration `TestMain` now seeds a test home,
  so a launch on `auto` does not depend on the accounts the testing machine registers.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
