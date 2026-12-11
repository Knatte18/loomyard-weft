# A torn circling decision file wedges the review round

`circling-decision-torn-wedge` · Task · bug, shed, burler, landing, arbiter · running · Code-Burler-Review

Six findings in the shed packages, each with a one-line fix.
Most are records written with a truncating `os.WriteFile`, which a kill or a full disk leaves empty or partial.

## A torn circling decision file wedges the review round

`createCirclingDecision` (`internal/shedadapters/circling.go:194-212`) opens `round-N-circling-decision.md` with `O_CREATE|O_EXCL`, then renders the frontmatter and writes it into the open file.
A failed render or write, a full disk, or a kill between the open and the write leaves an empty or partial file on disk; nothing removes it.
`readCirclingFile` (`circling.go:309`) then fails on that file with "must open with a --- frontmatter delimiter line" and reports it as existing,
so the Bouncer's read of the round fails, and every retry of `RecordCirclingDecision`, `recordAutoAccept` or `recordAutoContinue` returns `ErrCirclingDecided` because of `O_EXCL`.
The round cannot be decided again until someone deletes the file by hand.
A reader running beside the operator verb that records the decision can also see the empty file mid-write.

`settleCirclingAccept` (`circling.go:346-366`) rewrites the same file with a truncating `os.WriteFile` at line 362, so a kill there loses an accept already recorded.

Fix: write the decision through a temp file and a no-replace rename (`os.Link` or rename-no-replace), and the settle through an atomic replace.

## A torn tackler attempt record fails the driver at every tackler stop

`writeRecordJSON` (`internal/sheddriver/recordjson.go:15-27`) writes the tackler's `attempt.json` (`tacklerrecords.go:74`), its envelope (`tacklerrecords.go:204`) and its in-flight marker (`tacklerrecords.go:249`) with a truncating `os.WriteFile`.

A kill between the truncate and the write leaves a torn record.
`ListTacklerAttempts` (`tacklerrecords.go:95-116`) returns the first unreadable attempt's error, and both the driver's settle path and its fact gathering list attempts on every pass.
The driver then fails on that error at each tackler stop of the run until someone deletes the attempt directory by hand, and the tackler spawn count it reads from the listing is lost with it.

Fix: write the records through `fsx.AtomicWriteBytes`.

## A merge record read error replaces the record and drops its task base

The `AlignTip` seam the dependency-await rows get (`internal/shedrecipe/entries_dependencyawait.go:85-93`) reads the merge record with `landingshed.ReadMergeRecord`
and, when that read returns any error, writes a fresh record holding only `ParentBranch`, `MergedTip` and `AlignedTip`.
`ReadMergeRecord` (`internal/landingshed/mergerecord.go:64-77`) returns an error for a decode failure and for every I/O error other than a missing file, such as a permission or EIO error.
So a read failure on a record that exists and is sound replaces it, and its `TaskBase` is lost.

The next re-align of the after-plan row (`entries_dependencyawait.go:130-138`) then finds no task base and refuses, and its way forward is `goto Plan-Write`, which throws the plan away and writes it anew.
The comment above the seam justifies the replace for a record "no later pass could read", which holds for a decode failure only.

Fix: replace the record only on a decode failure, and return any other read error.

## A torn step envelope record reads as a finished step

The step recorder writes `<trace_id>.json`, a step's envelope record, with a truncating `os.WriteFile` (`internal/shedverbs/steprecord.go:93`), and its in-flight record the same way (`steprecord.go:79`).
The envelope file's existence is what marks a step finished:
`lastStepOf` sets `Finished` and `EnvelopePath` when the file stats (`steprecord.go:195-198`), `RunningStepPID` skips a step with one (`steprecord.go:115`),
and `loopExitStop` writes the interrupted record only when the file does not exist (`internal/shedverbs/loopwait.go:732`).

A step child killed mid-write leaves a truncated envelope.
`runChild` (`internal/shedverbs/loop.go:629-634`) fails to decode it and falls back to an interrupted result, but `loopExitStop` then skips its own record because the torn file exists,
and `lastStepOf` reports the step finished with an envelope path that does not parse.
The step's real outcome is lost and readers of the last step take it as finished.

Fix: write both records through `writeFileAtomically`, which the same package already uses for the pid and envelope files (`looppid.go:101-121`).

## The arbiter applied mark outlives a failed relaunch status write

`ConsumeAttempt` (`internal/shedarbiter/consume.go:57-63`) gives `shedengine.Relaunch` an `Admit` hook that writes the attempt's applied mark with `loomengine.MarkArbiterApplied`.
`Relaunch` calls `Admit` inside the status update's mutate callback (`internal/shedengine/goto.go:288`), before the new status is written.
When that status write then fails (full disk, rename error), the goto never lands but the applied mark stays on disk.
A retry refuses the attempt as already applied, so the arbiter's resume verdict is lost and the run waits on its parent.

The function's doc says the mark and the move "land under one hold of the status lock", which reads as if they land together; they share the lock, not the outcome.

Fix: remove the applied mark when the status write fails, or write the mark only after the write succeeds while the lock is still held.

## Shed docs omit the cancelled state and misstate a yield

Two doc statements in `internal/shedengine` say what the code does not do.

- The package doc (`internal/shedengine/doc.go:24`) says "The persisted states are running, paused, done, blocked, failed and awaiting."
  `StateCancelled` is also persisted (`status.go:20`, `status.go:29`, accepted at `status.go:39`), and the engine resumes a cancelled run like a halt.
- `Run`'s doc (`run.go:526`) says "A yield ends the loop with RunYielded, and the run is left exactly as it was.", and the package doc (`doc.go:23`) says "Shed persists nothing" on a yield.
  On a resumed blocked, failed or awaiting run, the resume write before the producer's call (`run.go:322-326`) has already set `running` and cleared the error,
  so a yield there leaves the status `running` with a free run lock, which readers take for a crashed driver.

Fix: name `cancelled` among the persisted states, and either restore the status on a yield after a resume write or say in both docs that it stays `running`.
