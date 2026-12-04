# Record and explain every gate tier run's machine placement

Whole Finalize tier2 runs never reached the farm, and nothing said why.
The run records show that no farm bar kept them here.
A barred run takes its local slots 3–7 ms after its wait starts (Finalize's tier4, which `farm: false` bars, over 13 runs).
Finalize's tier2 spent 650–1540 ms in 11 of its 13 runs, the time `placeTier` takes to read the run records and weigh the two machines.
So the machine choice placed those runs here.
It did so silently: a local grant from `placeTier` printed, logged and recorded nothing,
so the figures behind the pick, including the farm's queue report, were lost.

This change makes every placement visible:

- **Trace:** each tier run's placement is logged at Info as `gate test: tier run placed`.
  The line carries the farm bar or the cause that kept the run here.
  After a weighing it also carries the pick, both finishes, both run times, both waits, the local pool's size and holders, and the farm's slots, holders, queue and hold.
- **Run record:** a new `placement` field keeps the machine, the cause and the last weighing.
  The weighing is a `gateslot.ChoiceRecord` with the figures above, the local holders and queue tickets, and the farm's full queue report.
  A later read can then recover why a run stayed here.
- **stderr:** a run the machine choice keeps here prints the finishes, run times and waits it compared, under every `beam.gate_host`.
  A barred run still prints its bar only when the call asks for the farm.

The chooser itself is unchanged.
Its inputs at the time of these runs cannot be recovered, and changing it without the cause would be a guess.
A follow-up reads the new records of the next local pick and fixes the chooser at that cause.

## Design decisions

- `gateslot.Choice` now carries the local run time and both waits beside the finishes, so the record and the line show every term of each finish.
  `Placement.Record` turns a weighing into the record form together with the queues it read.
- The placement decision moves out of `runGreenAware` into `placeRun` (`internal/gatecli/farmroute.go`), which notes each outcome once.
  Every attempt record of the run, a farm fallback's local attempt included, carries the placement the run had when the record was written.
- The budget record types move from `internal/gateslot/runlog.go` to a new `budgetrecord.go`.
  The file-length ratchet entry for `runlog.go` drops to its new length.
- The `gatecli` package doc drops the sentence that a run with no farm up acquires local slots as with no farm.
  Its place goes to the new line and record behaviour, which keeps the ratcheted `doc.go` at its length.
- The investigation pointed first at the farm bar, a gate slot inherited from an enclosing run, and the missing toolchain probe.
  The records rule out the first two.
  The probe runs inside the farm attempt after the farm grants its slots, so its absence only says that no farm attempt ran.

## Tests

`TestPlaceRun_ARunKeptOnThisMachineSaysWhy` drives `placeRun` against a farm whose one slot is held for ten more minutes and a free local pool.
The run is kept here.
The test checks the exact stderr line with its figures, and the recorded weighing: a local pick, a 600 s farm wait, the farm's holder and the local slot count.
A second row checks that a `farm: false` tier records its bar and prints nothing under auto.
`TestChooseMachine` keeps the finishes and farm run time it pinned, and checks that each finish is its wait plus its run time.

## Merge danger

**Door:** one-way
**Blast radius:** gate
