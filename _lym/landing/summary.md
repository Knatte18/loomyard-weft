# runfsm: add the Parked state for runs waiting on dependencies

A run that yields at Ahead-Await or Dependency-Await commits a park mark in `_lym/loom/plan-ahead.json`,
but its shed state stays `running`, so every reader took it for a running run.
`runfsm` now derives a `Parked` state from that mark.

## What changes

- **State.** `Parked` ranks below Landed, Cancelled, Cancelling and Paused, and above Halted, Landing and Running.
  `runfsm.Act` answers it with a wait under the reason `parked`.
  The new `Aside.Park` reads the run as not parked.
- **Reading the mark.** `pairteardown.ReadRun` reads it for a running child, from the committed HEAD of the pair's records checkout, never the working file.
  With no pair on this machine it reads origin's records branch tip through the new `fabricengine.OriginRunRecordsFile`.
- **Hand runs.** `lym batten run` and `lym loom resume` refuse a parked run.
  The refusal names the way forward: wait for the owner machine's dobby, `lym loom goto`, or `lym batten cancel`.
- **Goto.** `lym loom goto` may now move a parked run although its shed state is running.
  It then clears the mark and leaves the run paused.
  A goto to Plan-Write also marks a record with an unsettled merged tip as merged and settled.
- **Cancel.** `lym batten cancel`, with or without `--remove`, acts on a parked run and clears the mark.
- **Resume pass.** A hidden `--resume-parked` flag on `lym batten run` sets the park aside.
  It is passed on to a hidden flag of the same name on `lym loom start`.
  Both refuse a run the parent's dobby state does not name.
  Under it, Run-Shed resets its respawn count once per process, since parking writes no status file
  and a run parked several times could otherwise get no `lym loom start`.

## Design decisions

- **Goto admission.** `shedengine.GotoRequest.AdmitRunning`, told through `shedverbs.Spec.GotoAdmitRunning`,
  is asked under the run lock.
  Loom admits only a run with a committed mark whose driver lock and batten run lock are both free,
  and holds both until the move and the `GotoAdmitted` hook are done.
- **The mark is cleared after the move**, so a refused goto leaves the run parked.
  If the clear fails, the goto fails with the move already written, and running the same goto again is the way forward.
- **A failed clear on cancel only warns**, because a cancelled run reads cancelled whatever the mark says.
- **An undecodable plan-ahead record reads as unparked**, with a warning, so a cancel can still end the run.
  `loomshed.ParsePlanAhead` now wraps `state.ErrDecode` for this.

## Tests

- `runfsm` tests pin that a run with a park mark reads `Parked`, below a cancel or a pause and never as running,
  that `Act` waits under `parked` and names the way forward, and that `Aside.Park` reads it as not parked.
- A `TestReadRun` row reads a parked run whose pair stands on another machine as `Parked`.
- A Run-Shed test pins that a `--resume-parked` pass spawns `lym loom start` for a driverless running child
  already respawned `respawnCap` times with no status write between.

## To check by hand

- **Nothing passes `--resume-parked` yet.** `spawnPass` in `internal/beamcli/dobbydeps.go` is unchanged,
  and the dobby plans no pass for a run whose verdict waits on the park.
  A run that parks therefore stays parked until someone moves it with a goto or cancels it,
  even after its dependencies land, although the refusal text already offers waiting for the dobby.
  Automatic resume, and freeing the parked run's slot, session and window, are not part of this change.
- **A paused parked run cannot be unpaused with tender.** `resumeAside` in `internal/tendercli/runintents.go`
  sets the pause aside but not the park, so `lym tender resume` refuses with the parked way forward.
  A goto or a cancel still moves or ends the run.
- **An undecodable plan-ahead record makes goto's way forward a loop.** `clearParkMarkAfterGoto`
  in `internal/loomcli/gotoresume.go` says to run the same goto again, which fails the same way
  until the record is repaired.

## Merge danger

**Door:** two-way
**Blast radius:** runfsm
