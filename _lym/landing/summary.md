# Farm: unleased budget re-runs run locally, slot changes drain the server

Two farm defects, both in the farm's start and run paths.

## A budget re-run the farm cannot lease no longer leaves a finding

A farm run whose package went over its time budget is run once more on the farm under the same lease.
When a draining listener refused that lease, the re-run judged no time, and the first farm time stood as a budget finding.
It failed the gate call although nothing had measured the package again.

Now a re-run the farm cannot start, or one that ends with no verdict there, gives the lease up and runs on this machine in slots of its own.
A run that opts into the hub's build runs it there first, unless the call already did.
The time of the local re-run is judged as any re-run's is.

When the re-run cannot run on this machine either, the farm time is unconfirmed.
The package gets a `rerun-void` notice (`gateslot.BudgetNoticeRerunVoid`) naming both causes, and no finding.
A pass with such a notice is not recorded as green, so a later call measures the package again.
A build that fails on this machine for the re-run still fails the run, with the build's exit code.

Changes are in `internal/gatecli` (`farmroute.go`, `budget.go`, `run.go`) and `internal/gateslot/budgetrecord.go`.

## A changed `gate.farm.slots` reaches the running farm server

A running farm server kept the slot count it started with, and `lym gate farm start` started nothing while a farm was connected.
A new count took effect only once the farm machine restarted.

Now `lym gate farm start` starts the farm's server when the connected farm offers another count than a `gate.farm.slots` above 0 names.
The start's handoff carries the named count, and the running server drains on a mismatch, ending once its active runs have.
The new server then serves with the new count.
A `gate.farm.slots` of 0 keeps the farm's own count, and every farm offers it.

Changes are in `internal/farmserve` (`handoff.go`, `serve.go`, `scheduler.go`), `internal/farmwire`, `internal/gatecli/farmssh.go` and `cmd/lymfarm`.
`docs/gate-farm.md` and the package docs describe both behaviours.

## Design decisions

- The count rides the handoff as a new `slots` field on `farmwire.Handoff`, appended and `omitempty`.
  A server that predates the field ignores it, and a handoff without it reads as naming no count, so it joins on the version alone.
- `farmserve.Options.NamedSlots` holds the count the start named, apart from `Slots`, the count the server offers.
  A start that names no count, such as the restart after an update, joins a running server whatever count it offers.
- The refusal text and the drain log name a slot count as a second cause beside another handshake version.
- The re-run runs locally and does not wait for the listener to come back.
  It still takes local slots through `acquireSlot`, which may wait for them.

## To check by hand

- Neither behaviour ran against a real farm machine.
  Raise `gate.farm.slots` while a farm server runs, run `lym gate farm start`, and confirm the next run sees the new count.
- Run a tier on the farm and replace the `lym` binary mid-run, so the re-run lease is refused, and confirm the over-budget package is re-run locally.

## Merge danger

**Door:** two-way
**Blast radius:** farm
