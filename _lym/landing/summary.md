# Write shed records whole and keep sound records on a failed write

Several shed records were written with a truncating `os.WriteFile` or an open-then-write.
A kill or a full disk between the two left an empty or partial file,
and readers took that file's existence as a fact: a decided round, a finished step, a listed attempt.
This change writes those records whole or not at all, stops two error paths from destroying sound state,
and corrects two `shedengine` doc statements.

## Circling decision file

`createCirclingDecision` (`internal/shedadapters/circling.go`) used to open `round-N-circling-decision.md` with `O_CREATE|O_EXCL` and then write into it.
A failed or killed write left a torn file that `readCirclingFile` could not parse,
and every retry of the decision returned `ErrCirclingDecided`, so the round stayed wedged until someone deleted the file by hand.

It now renders the content first, writes it to a temp file in the same directory, and publishes it with `os.Link`.
The hard link refuses a name already taken, so `ErrCirclingDecided` still holds, and the file appears complete or not at all.
`os.Link` is added to the allow-list in `internal/fslink/linkcalls_enforcement_test.go`, since `fslink` makes only symbolic links and junctions.
`settleCirclingAccept` now rewrites the file through `fsx.AtomicWriteBytes`, so a failed settle keeps the pending accept.

## Tackler attempt records

`writeRecordJSON` (`internal/sheddriver/recordjson.go`) writes the attempt, envelope and in-flight records through `fsx.AtomicWriteBytes`,
which also creates the directory, so the separate `MkdirAll` is gone.
`fsx` joins the package's allowed imports.

`ListTacklerAttempts` changes behaviour: a subdirectory with no `attempt.json` is now skipped as an attempt that never began, instead of failing the listing.
An `attempt.json` that exists but does not read is still an error naming the directory.
Without the skip, a write that fails before the rename leaves an empty attempt directory, and the listing would still fail at every tackler stop.
A skipped directory does not count toward the spawn budget.

## Step records

The step recorder in `internal/shedverbs/steprecord.go` writes its in-flight record and its `<trace_id>.json` envelope through the package's existing `writeFileAtomically`.
A torn envelope no longer marks a step finished for `lastStepOf`, `RunningStepPID` or `loopExitStop`.
The temp files end in `.tmp`, which the directory scans that match the in-flight suffix do not pick up.

## Merge record read error

`landingshed.ReadMergeRecord` now wraps a decode failure in the new sentinel `ErrMergeRecordUndecodable`.
The `AlignTip` seam in `internal/shedrecipe/entries_dependencyawait.go` replaces the record only when it is absent or does not decode,
and returns any other read error, such as a permission or I/O error.
Before, any read error replaced a possibly sound record and dropped its `TaskBase`,
and the next re-align of the after-plan row then refused and sent the run back to rewrite its plan.

## Arbiter applied mark

`ConsumeAttempt` (`internal/shedarbiter/consume.go`) writes the applied mark in `Admit`, inside the status update, before the status write that performs the goto.
A failed status write used to leave the mark on disk, so a retry refused the attempt as already applied.
`ConsumeAttempt` now wraps `Admitted`, which `Relaunch` calls only once the move is written,
and removes the mark when `Relaunch` fails after the mark was written but before the move was.
An error after the move keeps both the move and the mark.
The function's doc now says this instead of claiming the mark and the move land together.

## `shedengine` docs

- The package doc names `cancelled` among the persisted states, and says Shed never writes it itself and resumes a cancelled run as it does a halt.
- The package doc and `Run`'s doc no longer say a yield persists nothing or leaves the run exactly as it was.
  They now say a run resumed from a halt or at its start takes the resume write before its producer's call, so a yield there leaves the status `running` with the run lock free.
  The behaviour is documented, not changed: a yield after a resume write still does not restore the earlier status.

## Tests

A new Linux-only test kit, `internal/testkit/fsizekit`, runs a stretch of a test under a small `RLIMIT_FSIZE`,
so a write fails part-way with `EFBIG` as a full disk would fail it.
New tests use it for the circling decision and settle, the tackler attempt write, the step envelope write and the arbiter's status write;
each checks that the record is absent or unchanged after the failed write.
All but the step envelope test then check that a retry succeeds;
the step test checks only that the step still reads as running and unfinished.
`entries_dependencyawait_unix_test.go` makes the merge record unreadable with mode `0` and checks that the row fails and leaves the record, task base included.
It skips under root.

## Check by hand

- The `fsizekit` tests change a limit the whole test process shares, so they do not call `t.Parallel`.
  Confirm no goroutine of another test in those packages writes files while one of them runs.
- Neither `fsx.AtomicWriteBytes` nor `writeFileAtomically` calls `fsync`.
  The records are now safe against a kill or a full disk, not against a power loss.
- A kill after the temp file is created but before it is removed leaves a stray `.tmp` file beside the record; nothing removes it.

## Merge danger

**Door:** two-way
**Blast radius:** shed
