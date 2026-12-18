# Clear a pause that ends a parent lock wait, so a resume waits again

A run that waits for the parent lock while `lym loom pause --after <row>` names that row halts the row.
The halt note told the operator to run `lym loom goto --to <row>` and then `lym loom resume`.
Following it brought the same halt again, and a run halted four times in a row while another run held the lock.
The note named a way forward that did not wait for the lock, and the pause stayed attributed to the halt.

Closes #500

## What changes

- The write that records a halt ending a parent lock wait now clears `pause_after` and `pause_after_by`.
  It clears them only while `pause_after` names the halted row; a pause after another row stays, and so does `pause_before`.
  A resume then waits in the lock queue again until its turn comes.
- The halt note no longer prescribes `goto`.
  It says the pause is cleared and names `lym loom resume` as the way forward, which waits in the queue again.
  When a holder is known the note names it and says the wait lasts until that holder frees the lock.
  When the last attempt found the lock free and another run's turn first, the note says the run is waiting behind other runs.
- Both lock-taking rows end the wait this way: Finalize, and the dependency-await row that merges the parent.
  `parentGuard.ensure` and `MergeParent` return the halt reason together with `parentlock.ErrPaused`.
  Finalize reads that through the new `lockEnding` helper, and the dependency-await row sets the new `OutputPointer.ClearPauseAfter` itself.
- The parent lock seams of the landing move from `internal/loomcli/landingdeps.go` into the new `internal/loomcli/landingparentlock.go`, unchanged.
  The move shrinks `landingdeps.go`, and its entry in the file-length ratchet in `cmd/lym/filelength_test.go` is lowered to match.

## Design decisions

- The pause is cleared in the same status write that records the halt, through `ClearPauseAfter` on `OutputPointer`.
  A halt that spent no pause leaves `pause_after` recorded, as before.
- The halt stays a halt rather than a Stuck the run routes on, so the run still blocks at the row and a resume re-calls it.
- `contracts/specs/loom-status-spec.md` and the package docs of `internal/shedengine` and `internal/landingshed` state the new exception to "a halting outcome leaves `pause_after` recorded".

## Merge danger

**Door:** two-way
**Blast radius:** loom
