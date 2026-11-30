# dobby: close parked runs and resume them before new starts

A run parked at a dependency wait row now gives up its run place, session and window while it waits,
and the dobby resumes it by itself once its dependencies land.
This builds on the `runfsm.Parked` state and the hidden `--resume-parked` flag.

## What changes

- While the entry's current `depends_on` lists a pending dependency, a parked run takes no slot under `beam.max_runs`.
  The dobby ends its processes and reed session, and with them its terminal window, once per park.
  It closes nothing while a resume is in flight, a batten or child driver lock is held, or a cancel is under way.
- Pass planning, run notices and the stall chase skip a parked run, so it is not reported as a dead driver.
  Its pair stays local.
- A hub start, a beam start and a hibernate wake leave a parked run's session and window closed.
- Once nothing is pending, the dobby resumes the run before it starts any new task, under the same `beam.max_runs`.
  A run covered by a pause or hold is skipped.
  A run that finds no free slot is first in line for the next one.
- After `battenshed.RespawnCap` resumes with the park mark still committed, the dobby stops
  and posts one dead-driver notice.
  The way forward it names is `lym loom goto --to <row>` in the task worktree, then `lym loom resume`.
- `lym reed down` now ends the session of a parked run instead of refusing it as running,
  unless a batten process, Go driver, step loop or unparked driver strand of the pair is live.
- The resume pass never got past its first row: `batten run` runs each row in a `batten step` process,
  and `--resume-parked` was not passed on to it.
  `batten step` now takes the hidden flag, and the new `shedverbs.LoopSpec.ChildFlags` carries it to the loop's processes.
- `internal/heddleengine/glossary.md` defines "parked run".
- A test-support fix: `lymbin.InstallFarm` holds `syscall.ForkLock` while it writes the executable,
  so a concurrent fork cannot make the later start fail with `text file busy`.

## Design decisions

- The park mark counts only once committed.
  An uncommitted mark reads as a running run, which the dobby drives and `lym reed down` refuses.
- A resumed run still reads `Parked` until its mark's clear is committed.
  It counts as resuming only while the dobby's spawned pass is in flight or the batten or child driver lock is held.
  While resuming it holds a slot and is neither closed nor resumed again.
  Once the pass has exited and both locks are free with the mark still committed and nothing pending,
  it holds no slot and is resumed again, up to the cap.
- The dobby counts resumes itself, in the new `park` field of its state record,
  because the resume pass resets Run-Shed's respawn count.
  A spawn that fails does not count and is a failing pass of the run.
  The count resets once the run reads unparked or has a dependency pending.
- `lym reed down` reads the run's other records only when a committed park mark exists,
  so a failure there cannot block the down of an unmarked run.

## Test coverage

- `internal/dobbyengine/parked_test.go` (tier0):
  - a run with a dependency pending takes no slot and gets no pass or notice;
  - a run with nothing pending resumes before a released task starts;
  - no resume while a dependency is pending or a pause covers the run;
  - a tick during a resume closes nothing, keeps the slot and does not resume the run twice;
  - only as many runs resume as there are free slots;
  - after the cap, no more resumes, and the notice names the cap and the way forward.
- `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` reads the pending dependency off the entry's current `depends_on`.
- Tier2, against a real tmux server:
  `integration_parkedreeddown_test.go` in `internal/loomcli` ends the session only once the park mark is committed,
  and `integration_parkedresume_test.go` there has a resume pass reopen it.

## To check by hand

- Hub-wide cap, in `resumeParkedRuns` (`internal/dobbyengine/parked.go`)
  and `HubSlots` (`internal/battencli/dobbyreads.go`):
  a parked run should hold no slot under `beam.hub_max_runs`, and a resume should take a slot under both caps.
  Neither is fully built.
  A dobby leaves its own parked runs out of its count, but `HubSlots` still counts those of the hub's other dobbies,
  and a resume checks `beam.max_runs` only.
- Paused parked runs, in the same resume path:
  a parked run that a pause intent holds reads `Paused`, so the dobby does not resume it.
  `lym tender resume` sets the pause aside, reads `Parked` and refuses, so the pause cannot be lifted while the run is parked.
  Either the resume pass should lift such a pause, or the refusal should name a way forward that works.
- A resume reopening the session, from the dobby's side (`internal/beamcli/dobbydeps.go`):
  let a running dobby resume a parked run once its dependencies land,
  and check that the session and terminal window reopen and the run goes on past its wait row.
  No test does this.
  `spawnPass` refuses to spawn under test, so `TestPassArgs` pins the arguments the dobby would pass,
  and `TestIntegrationParkedResume_ReopensTheSession` types its own `batten run <slug> --resume-parked`.
  That test keeps the dependency pending, so the resumed driver parks again.
- Close a parked run under a running dobby and check that its terminal window goes too; no test covers the window.
- The `lymbin.InstallFarm` fix has no test, since the failure depends on the timing of a concurrent fork.

## Merge danger

**Door:** two-way
**Blast radius:** runs
