# Report the gate and farm bug hunt

Adds `docs/research/bug-hunt-gate.md` and lists it in `docs/research/README.md` under bug-hunt.
The report covers a read-only hunt for faults no test caught in `internal/gatecli`, `gaterun`, `gatecore`, `gatefixer`, `gateslot`, `farmlisten`, `farmserve`, `farmwire`, `farmcore`, `cardverify`, `verifyrun` and `driftengine`.
It looked for races, dropped errors, non-atomic writes, stale reads, unbounded waits, unchecked paths and docs the code contradicts.
No code changes.

The eleven faults filed as bug notes, ranked by harm:

- `card-line-kill-reused-pgid`: a card-verify run's `line.json` outlives its line.
  When a later call supersedes that finished run, it SIGKILLs any process group that has since reused the group id.
- `farm-junit-fifo-hangs-run`: the farm opens the results file before checking its mode.
  A FIFO left at that path blocks the run forever, and its slots are never freed.
- `gatefixer-await-error-kills`: one failed read while a cold fixer is polled stops that fixer as died and spends one of the visit's fixer attempts.
- `gate-slot-inherit-any-holder`: an inherited gate slot is accepted whenever anyone currently holds it.
  A process that outlived its tier can then start gate calls that run outside the pool.
- `drift-active-skips-slot-wait`: a drift capture waiting for a gate slot holds no lock and reads as idle to the step idle check.
- `farm-dep-fetch-no-deadline`: dependency fetches for a farm run have no timeout and run while the farm lease is held.
- `farm-tree-store-wipe-sibling`: a failed farm checkout deletes the tree store that a granted sibling run was told holds its tree.
- `farm-results-over-relay-buffer`: the farm may send a results file larger than the listener's per-run buffer.
  When the client lags, the run is cancelled after it finished.
- `gate-run-record-name-collision`: red-first's per-package runs in one process can share a run record name within one second.
  The second record then replaces the first.
- `gate-slot-hold-bound-doc`: the `gatecli` doc bounds a slot hold by one tier timeout.
  In the code, the build, the retry and the budget re-run all run inside the same hold.
- `card-verify-plan-edit-doc`: `runCard`'s comment says an edited plan is refused, but only a plan that lost the card is.

The report also lists the faults left unfiled with the reason for each, and the places read and found sound.

## Design decisions

- Eleven faults were filed rather than the cap of twelve.
  The twelfth candidate claimed that the farm listener's "spawns nothing" comments were false.
  It was dropped because the phrase means no child process there, and the listener starts none.
- Every filed fault was read in the code twice: once when it was found and once before filing.
  Faults left unfiled were read once, and the report says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
