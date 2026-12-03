# orch stop keeps the orch run directory until its resume

`lym orch stop`, and `lym beam stop` through it, removed the orch strand and left the orch run's `run.json` reading `running`.
The orphan sweep keeps a run directory with a gone strand only when its record reads `stopped` and resumable,
so once the directory passed the age guard, any other start in the worktree swept it.
The next `lym beam start` then resumed the orch session without the record that names its account, and picked an account afresh.

## What changes

- `stopOrch` (`internal/orchcli/stop.go`) first records the orch run as stopped and interrupted, then removes the strand as before.
  The sweep's keep for a stopped run a later start may resume now spares the directory until the resume reads it.
- `Runner.RecordInterruptedStop` (`internal/shuttleengine/stop.go`) is the new shuttle entry for this.
  It writes the same stop record `StopStrand` writes, with `interrupted` set, and leaves the strand to its caller.
  `stopRecorded` is split into `recordStop` and the strand removal, so both paths share one record write.
- `Runner.Start` sets aside the run a resume names in `Spec.ResumeRunDir` once the resumed session is up.
  The session runs on in the new run, so the old record no longer offers it to a later start, and the next sweep removes the old directory.

## Design decisions

- A failed record write is logged and the stop still removes the strand.
  Taking the orch down matters more than the account keep, and the failure costs only that account choice on resume.
- The stop is recorded whenever orch state names a strand, tracked or not.
  A record already terminal keeps its outcome, so a second stop changes nothing.
- Setting aside the resumed run is needed to keep run directories from piling up: without it, every stop-and-resume cycle would leave one kept directory behind.
  It applies to every `Runner.Start` that names `ResumeRunDir`, not only the orch's.
  The relaunch paths that also set `ResumeRunDir` reuse their own run directory and do not go through `Runner.Start`, so they are unaffected.
- The orch's interrupted record cannot trigger shuttle's crash resume of the orch role:
  each orch launch names a fresh timestamped sentinel output file, and crash resume needs the same output files.

## Tests

- `TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep` pins the record (`stopped`, interrupted, no strand removal), that a guid with no record is no error, and that the sweep keeps the directory afterwards with no live strand.
- `TestRunner_Start_SweepKeepsTheResumedRunDir` now also asserts that the resumed run is set aside.
- `TestStop` in `internal/orchcli` adds the record step and its order before the removal, and a row where the record fails and the strand is still removed.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
