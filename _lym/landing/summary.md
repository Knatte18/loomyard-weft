# At full autonomy, re-run once a landing halted on a transient kind

At `full` autonomy, a landing that halts only because test packages ran over their time budget, or because a memory pressure stop hit its gate, now gets one re-run from the driver before the stop goes to the orch.
A package that runs over budget on both runs, and every other landing halt, is handed back as before.

## A typed landing-halt kind

Until now a landing halt was a reason string that `landingshed.HandsBack` sorted by prefix.
Each landing halt now also carries its cause as a `landingshed.HaltKind`.

- `shedengine.OutputPointer.HaltKind` carries the kind from the producer, and the engine writes it to `Status.HaltKind` (`halt_kind`) only when a Halt Stuck blocks the run.
  Every other status write, goto and relaunch included, clears it, so a driver restarted at the stop still reads it.
- `landingshed` sets a kind at every halt whose reason opens with `LandingStopPrefix`, through one helper, `landingHalt` in `stuck.go`.
  Gate halts take their kind from the verify result (`gateHaltKind`).
  Fixer ends take theirs from `fixerOutcome.haltKind`, and `parentGuard.stillHeld` returns its kind with its reason.
- `TransientHalt` names the transient kinds: `budget-only` and `memory-pressure`.
- A merge fixer's escalate that the arbiter judges first (`EscalateStopPrefix`) is no landing halt and carries no kind.
  PR-Review halts carry none either.

## The driver's re-run

`sheddriver`'s rule table gains a row just before the landing hand-back row.
It matches a blocked landing halt that meets all four of these conditions:

- its status records a kind that the told `Deps.TransientLandingHalt` check marks transient;
- the `landing-rerun` row of the settlement table answers `lym` at the run's level;
- no re-run is recorded in the current visit of the row;
- `stopclass.Settle` does not give the landing class to the operator at the row's halt count.

The driver then records a `landing-rerun` settle record and steps the run again.
Finalize re-enters, takes the parent lock and runs the landing gate again.

- A visit is the run of history entries at the row that ends at the halt entry.
  A goto onto the row starts a new visit.
  The settle records persist, so a driver restarted after a re-run grants no second one in the same visit.
- The halt that was re-run stays in the row's history, so the third halt at the row still reaches the operator.
  `ClassLanding`'s lym bound stays 0.
- The driver reads only the kind, never the reason text.
- Both `lym loom drive` and `lym batten run` wire the check to `landingshed.TransientHalt`.
- `loomengine.SettlementEventDraft` records the re-run as a `lym-settle` hub event whose actor is the new `hubevents.ActorLym` (`lym`).

## Design decisions

- The decision listed eleven causes, but more halts open with `LandingStopPrefix` than those eleven.
  Every one gets a kind, so no landing halt goes without one.
  The added kinds are an undecodable attempt record, an unreadable parent lock record, a fixer change over the caps, a fix review that changed the task branch, a refused parent push, a failed GitHub call, a failed task push, a pull request the landing cannot go through, and a pull request merged on GitHub that the parent pair could not take.
- The re-run applies to both landing rows, Parent-Align and Finalize, because both rows' gates halt on the same two transient kinds.
- The acceptance criterion asks for one broad driver test covering D4 and D5.
  The D4 cases are already covered by the earlier change that added the extra review round.
  So `TestGoDriver_LandingRerun` covers the D5 cases:
  - the first transient halt is re-run and the second is handed back;
  - a spent fixer's halt is handed back at once;
  - at `halts` the halt is handed back as before;
  - a restarted driver grants no second re-run;
  - a later visit of the row, after other rows or after a goto, gets its own re-run, and its next halt is the row's third and goes to the operator.
- `appendToFile` moved from `drive.go` to `reportfiles.go` so that `drive.go` shrinks below its file-length ratchet entry.
  The entry is lowered to 1208.

## To check by hand

- No live run at `full` has been driven through a re-run.
  The re-entry of Finalize under the parent lock after a `landing-rerun` step is covered only by the existing step semantics: a step on a blocked run resumes it.
- A landing halt recorded by a build older than this change has no `halt_kind`, so it is handed back and never re-run.

## Merge danger

**Door:** one-way
**Blast radius:** landing
