# Stop a paused parent lock wait from halting again on every resume

Closes #500

A `lym loom pause --after <row>` that names the row waiting for the parent lock ends the wait and halts the row.
Until now the condition stayed recorded after it fired.
The halt note's way forward was `lym loom goto --to <row>` and then `lym loom resume`.
A relaunch onto the row keeps pause conditions as they stand, so each goto and resume met the same `pause_after`.
The row halted again within seconds, with the same note, and only the operator could break the loop.

The pause now fires once.
When the lock wait ends on a `pause_after` that names the waiting row, it clears `pause_after` and its label in the run's status file.
Any later re-entry of the row then waits in the queue again until the lock frees, whether it comes from a goto, a relaunch or a plain resume.
The halt note says that the pause is cleared,
and it names `lym loom resume` as the way forward, which waits until the named holder frees the lock.

## Design decisions

- The parent lock guard's pause seam in `landingshed.ParentLockDeps` is renamed from `PauseRequested` to `ConsumePause`, since it now writes as well as reads.
  The loom wiring in `internal/loomcli` reads the status file first and takes the status write lock only once a pause names the waiting row.
  The wait polls the seam, so a poll with no pause writes nothing.
  Under the write lock it checks again, and leaves alone a pause that was cleared or moved since the read.
- Clearing the condition at the point it fires matches how the engine treats a fired `--before` or `--after` at a row boundary, which also clears the condition.
  The other way to break the loop was to make relaunch clear pause conditions.
  It was not taken, because relaunch keeps them on purpose, so that an operator's pause still holds across an automated re-entry.
- The halt stays a blocked stop at the row.
  It is the stop the operator asked for, and the change only makes its way forward work.

## Merge danger

**Door:** two-way
**Blast radius:** landing
