# A parked run reads Parked; goto, cancel and resume passes handle it

A run waiting on a pending dependency at Ahead-Await or Dependency-Await commits a park mark in its plan-ahead record and yields.
Its shed state stays running, so until now it read as Running, `loom goto` refused it as running, and nothing told a parked run from a live one.

## What changes

- **State.** `runfsm` gains `Parked`, ordered below Landed, Cancelled, Cancelling and Paused and above Halted, Landing and Running.
  A cancel or pause of a parked run therefore still reads as such.
  `Act` answers it with a wait under the new reason `parked`.
  The refusal names the row and a three-way way forward: wait for the dobby's resume, `loom goto` in the task worktree, or `batten cancel`.
  `Aside.Park` sets it aside.
- **Read.** `pairteardown.ReadRun` fills `Records.ParkedAt` for a running child only.
  It reads the mark at the committed HEAD of the pair's records checkout when the pair stands here, never from the working file.
  Otherwise it reads it at origin's fetched records branch tip through the new `fabricengine.OriginRunRecordsFile`, beside `OriginRunStatus`.
- **Goto.** `shedengine.GotoRequest` gains `AdmitRunning`, which the recipe tells through `shedverbs.Spec.GotoAdmitRunning`.
  Under the run lock, loom admits a running run whose committed record holds a park mark while its driver lock and batten's run lock are both free.
  Every other running run is refused as before.
  Once the move is written, the `GotoAdmitted` hook clears the mark and commits the clear (`pairteardown.ClearParkMark`).
  A goto to Plan-Write also marks a record holding a merged tip, and not yet settled, as merged and settled.
  A failed clear fails the goto after the move, naming the same goto as its way forward.
- **Cancel.** `batten cancel` clears the park mark before it finishes or removes the run.
  A failed clear is a warning in the report, since a cancelled run reads cancelled whatever the mark says.
- **Resume pass.** `batten run` and `loom start` gain the hidden flag `--resume-parked` (`shedrun.ResumeParkedFlag`), which sets the park aside.
  Each verb refuses the flag unless the parent's dobby state names the run, read as `--continue-pass`'s check reads it, and that refusal carries the parked way forward.
  Batten passes the flag through `childStartArgs` to the child's `loom start`.
  Under the flag, Run-Shed resets its respawn count once per process, so a run resumed after several parks gets its spawn.
  Without the flag, `batten run` and `loom resume` refuse a parked run with the parked refusal.

## Design decisions

- `pairteardown` holds `CommittedParkMark` and `ClearParkMark`, the one reader and writer of the mark outside its row,
  since both loomcli and battencli already import it.
- The parent-dobby read that `refuseContinuePass` made moves into `battencli.dobbyRunOf`, shared with the new `UndrivenReason`, so both flags judge "the dobby drives this run" the same way.
- loomcli's `runVerdict` seam and battencli's `hubRunVerdict` and `judgeAfterCodeTipFetch` now take the aside, in place of a fixed shed-pause aside.
- The cancel's clear warns instead of failing, because Cancelling and Cancelled outrank Parked.

## Tests

- `TestDerive` and `TestAct` in `internal/runfsm`: Parked's precedence over Running and Halted, Paused and Cancelling over Parked, the wait and its exact refusal, and the park aside.
- `TestReadRun`: the mark read here and from origin, where the run derives Parked; no read for a blocked child; a read error.
- `TestOriginRunReads`: `OriginRunRecordsFile` for a present file, an absent path and an unpushed slug.
- `TestGoto_RunningRunRefusedUntilPaused`: the admission admits, refuses and fails to decide.
- `TestInnerRun_RespawnCapStopsWithoutProgress`: a resume-parked pass spawns a child already at the cap.
- `TestParkedGoto_OverRealHub`: a goto of a parked run to its own row clears the mark; one to Plan-Write settles the record; a run with no mark or a held driver lock is refused; a failed clear names its way forward.
- `TestStart_RefusesResumeParkedForARunTheDobbyDoesNotDrive`, `TestBattenPreRun_ResumeParked`, the parked row of `TestBattenRun_RefusesWhileAPauseCoversTheSlug`, the aside rows of `TestStartAndResume_RefuseARunOwnedElsewhere`, and the park-mark rows of `TestCancelRun`.

## To check

- Until the dobby skips parked runs and ends their processes, a continue pass reaching Run-Shed over a parked, driverless child spawns `loom start` without the flag.
  That start is refused as parked, and the spawn fails.
  The dobby's own handling of parked runs is separate work.
- A Go driver still alive across a park holds its driver lock, so a goto refuses it as running until that driver ends.

## Merge danger

**Door:** two-way
**Blast radius:** runs
