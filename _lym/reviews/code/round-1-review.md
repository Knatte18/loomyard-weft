---
verdict: APPROVED
---

The diff makes the change the board entry asks for.
A run whose batten state is `cancelled` is dropped from the dobby's driven runs unless a pass of it is in flight.
It therefore takes no `beam.max_runs` slot, is owed no pass, and its state entry, with the owed full pass, is dropped.
`BuildView` neither lists it nor counts it, and still shows its kept pair.
`HubSlots` leaves it out of other dobbies' `beam.hub_max_runs` counts.
Every lens returned no finding, and the handler's holistic pass found none either.

Focus entries settled:

- `drivePasses`: no reader of `d.runs` needs a cancelled run.
  The leftover teardown, the kept-pair notice, `clearDoneRuns` and the catch-up read `d.listedRuns`, which is cloned before the filter.
  The dropped state entry loses nothing a later run reads, since the cancelled record refuses every start (`cancelledRunRefusal`, `internal/battencli/dobbyreads.go:737`).
  `leftoverKind` still guards an owned-elsewhere run through `run.OwnedElsewhere`.
- `BuildView`: a done run cannot enter `Kept`, since `keptPair` requires the FSM state `Cancelled`.
  `slotRuns` leaves a cancelled run out whether or not its driver lock is held.
- `HubSlots`, `slotRuns`, `runGoing` and `countsAhead` agree on the rule.
  The scheduler differs from the view and the hub count only for a cancelled run with a pass in flight, which is judged below.
- Tests: each case is a row or extension of an existing broad test, none is loosened, and each fails on the pre-fix code.
- The `Root-Cause:` trailer names the defect removed: the run filters and the hub count dropped only state `done`.
  The doc comments and `doc.go` match the code.
  The change description's claims, `two-way` door and `dobby` blast radius hold for a filter change that alters no record format.

## Rejected

- The scheduler counts a cancelled run with a pass in flight, while `BuildView` and `HubSlots` do not.
  This is no defect: the cancel takes the driver lock before it finishes, the dobby spawns no pass for a cancelled run, and a pass begun earlier refuses at once on the cancelled status, so the window lasts one pass at most.
