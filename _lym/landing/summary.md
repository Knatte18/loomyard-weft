# dobby: free a parked run's slot and session, resume it before new starts

A run that yields at Ahead-Await or Dependency-Await is judged `runfsm.Parked` from its committed park mark,
but until now the dobby treated it as any waiting run: it held a slot under `beam.max_runs`, kept its reed session and window,
and nothing resumed it once its dependencies landed.
The dobby now frees what a parked run holds while it waits, and resumes it ahead of new starts once nothing is pending.

## What changes

- **Slot.** `DobbyRuns` marks each run whose board entry has a dependency pending over its current `depends_on`,
  and a parked one with a dependency pending carries `NoSlot`.
  A parked run with nothing pending takes no slot either until it is resumed;
  from the resume pass's spawn to the committed clear of its mark it takes one,
  for as long as the pass is in flight or its batten or child driver lock is held.
- **Close.** While a dependency is pending, the dobby ends the run's processes and reed session once per park
  through the new `CloseParked` seam, wired to `reedcli.DownWorktree` over the pair; the window, which runs `lym reed attach`, closes with the session.
  It closes nothing while a pass of the run is in flight, its batten driver lock is held or a cancel is under way,
  and a failed close is retried on the next tick.
- **Session down.** `pairteardown`'s session-down check now lets a parked run through when no registered batten is alive,
  read from the committed mark through `ReadRun` and `runfsm.Judge`.
  A mark only written in the working file does not count, so a run still at work is refused as before.
- **Resume.** Once nothing is pending, the dobby resumes a parked run before its start step,
  under the same `beam.max_runs` count, each resume taking a slot before the next is weighed.
  It skips a run whose resume is in flight or whose driver lock is held, one whose verdict waits on anything but the park,
  one a cancel is under way for, and one a pause or hold covers.
  The resume pass is `lym batten run <slug> --resume-parked`, with no `--no-reopen`, so batten reopens the window and the child's start brings the session up.
- **Resume cap.** `RunState.Park` counts the resumes, and the count resets once the run reads unparked or a dependency pending.
  After `battenshed.RespawnCap` resumes with the mark still committed, the dobby stops resuming the run
  and posts one dead-driver notice naming the cap, with the way forward `lym loom goto --to <row>` to the run's own row, then `lym loom resume`.
- **Notices.** The run notices and the stall chase skip a parked run, so it is never reported as a dead driver,
  but for the resume cap's notice.
- **Glossary.** `internal/heddleengine/glossary.md` gains the parked-run line, which tells a parked run from a halted run's parked driver.

## Design decisions

- **"Its driver lock" covers the child's.** After the resume pass exits, the child's driver runs in the task worktree
  until it clears the mark, while batten's own driver lock is free.
  Counting only batten's lock would read that interval as awaiting resume and spend the cap within a few ticks,
  so a held child driver lock also counts as resuming. `DobbyRuns` reads that lock for parked runs only.
- **The close goes through reed down.** `EndBeforeSessionDown` already ends the pair's registered processes, sparing the dobby,
  before the session is killed; admitting a parked run there gives the dobby one call for processes, session and window,
  and lets `lym reed down` close a parked run by hand too.
- **The start paths needed no change.** A dobby's start after a hub start, a beam start or a hibernate wake owes its runs a full pass or a lift pass,
  and both pass planners give none to a run whose verdict waits on the park. `planLiftPass` acts only on an act verdict or a shed pause.
- **`beam.hub_max_runs` is unchanged.** The hub count other dobbies read still counts a parked run;
  excluding it there would read every run's records on each hub count.
- **Resume is a seam of its own.** `Deps.ResumePass` stands beside `SpawnPass`, so the existing pass seam keeps its signature.

## Tests

- `TestParkedRuns` in `internal/dobbyengine` pins, over the pass harness:
  - a parked run with a dependency pending takes no slot, gets no pass, is read for no run notice and is closed once;
  - a run read unparked, as before its mark's commit, is driven and never closed;
  - no close while its batten driver lock is held, and a failed close is retried;
  - a parked run with nothing pending resumes before a released task starts;
  - no resume while a dependency is pending, a pause covers it, its verdict waits on more, or a cancel is under way;
  - a tick between a resume and the clear ends nothing, keeps the slot and resumes once, with the pass in flight and then with the child's driver lock held;
  - with more runs ready than free slots only as many as are free resume;
  - after the cap's resumes it resumes no more and notices once, with the exact text;
  - a pending dependency resets the count.
- `TestEndBeforeSessionDown` gains rows for a parked run with a live driver strand, which goes through, and one with a live batten, which is refused.
- `TestPassArgs` in `internal/beamcli` pins that the resume pass carries `--resume-parked` and no `--no-reopen`.
- `TestIntegrationParkedReedDown_ClosesTheSessionOnlyOnceTheMarkIsCommitted` in `internal/loomcli` runs against a real tmux server:
  with the mark only written and the run's driver lock held, the down is refused and the session stays; once the mark is committed, the down ends it.
- The single commit of the park mark on a later yield, and the commit of a mark left uncommitted, are pinned by `TestDependencyAwait_Call_ParksOnAPendingDependency`;
  that a written but uncommitted mark reads as running is pinned by `TestReadRun`.

## To check by hand

- The resume of a live run end to end, from the dobby's spawn to the reopened window and session, has no automated test:
  the pass spawn is refused under test, so the reopen rests on `TestPassArgs` and batten's existing reopen of a resumed run.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
