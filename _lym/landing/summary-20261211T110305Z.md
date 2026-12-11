# Keep shed records whole when a write fails part-way

Several records in the shed packages were written with a truncating `os.WriteFile`, or created and then filled.
A full disk, a write error or a kill part-way left a partial file, and the readers of those files then failed on every pass or misread the run.
This change writes each such record whole or not at all, and fixes three related faults.

## Changes

- **Circling decision** (`internal/shedadapters/circling.go`).
  `createCirclingDecision` used to open the decision file with `O_EXCL` and then write it.
  A failed write left a partial file, which `readCirclingFile` refused, and `O_EXCL` then refused every new record for the round.
  The file is now written to a temp file in the run directory and published with `os.Link`.
  The link refuses a name already taken, so `ErrCirclingDecided` keeps its meaning,
  and a failed write leaves no file, so the round can be decided again.
  `settleCirclingAccept` now replaces the file through `fsx.AtomicWriteBytes`, so a failed settle leaves the pending accept in place.
- **Tackler records** (`internal/sheddriver`).
  `writeRecordJSON` writes `attempt.json`, the envelope and the in-flight marker through `fsx.AtomicWriteBytes`.
  `ListTacklerAttempts` now skips an attempt directory with no `attempt.json`.
  The driver writes that file before it spawns, so such a directory holds an attempt that never began.
  An `attempt.json` that does not read is still an error.
- **Merge record** (`internal/landingshed`, `internal/shedrecipe`).
  `ReadMergeRecord` wraps a decode failure in the new `ErrMergeRecordUndecodable`.
  The dependency-await `AlignTip` seam writes a fresh record only for an absent or undecodable record.
  It returns any other read error, such as a permission error, so a sound record keeps its `TaskBase`.
- **Step records** (`internal/shedverbs/steprecord.go`).
  The in-flight record and the envelope record go through the package's `writeFileAtomically`.
  A step is marked finished by the envelope file existing, and a torn file used to mark a killed step finished.
- **Arbiter applied mark** (`internal/shedarbiter/consume.go`).
  `Admit` writes the applied mark under the status lock before the status write.
  When that write fails, `ConsumeAttempt` now removes the mark, so a retry consumes the attempt instead of refusing it as already applied.
  The mark stays when the move was written and only the `Admitted` hook failed after it.
  The doc no longer says the mark and the move land together.
- **Shed docs** (`internal/shedengine`).
  The package doc names `cancelled` among the persisted states.
  The package doc and `Run`'s doc now say that a yield after the resume write leaves the status `running` with the run lock free.
  They used to say the run was left as it was.

## Design decisions

- For the yield, the docs now describe what the code does; the code is unchanged.
  Putting the earlier status back on a yield would add a second status write on a path every waiting row takes.
- The tackler listing skips a directory with no `attempt.json`.
  The atomic write alone still leaves the directory, created before the write, when the write fails.
  Without the skip, the listing would still fail on that directory at every stop.
- The decision file is published with `os.Link` rather than a Linux-only rename-no-replace, so the write stays portable.

## Tests

Each fix has a test that fails on the code before it.
A new test kit, `internal/testkit/fsizekit`, runs part of a test under a small `RLIMIT_FSIZE`.
A write past the limit then fails part-way, as on a full disk.
The limit is process-wide, so the tests that use it are Linux-only files and do not run in parallel.

- `TestCirclingDecision_FailedWriteLeavesTheRoundDecidable`: after a failed decision write the round is still pending, and after a failed settle the accept is still readable; both retries succeed.
- `TestListTacklerAttempts_FailedAttemptWriteListsNoAttempt`: a failed attempt write lists no attempt and no error.
- `TestStepRecorder_FailedEnvelopeWriteLeavesTheStepUnfinished`: after a failed envelope write the step still reads as running.
- `TestConsumeAttempt_FailedStatusWriteLeavesTheAttemptUnapplied`: after a failed status write the attempt has no applied mark, and a retry moves the run.
- `TestDependencyAwaitEntry_KeepsAnUnreadableMergeRecord`: a merge record made unreadable with `permkit.Chmod` fails the row and stays as it was. It skips as root.

## Merge danger

**Door:** two-way
**Blast radius:** shed
