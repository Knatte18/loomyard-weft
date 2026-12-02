# Overview lists the implementer row's batches with state and time

While a run is at the implementer row, neither the batten overview nor `lym beam status` showed how far the row had come.
Weaver and Webster both run one agent per batch, but nothing said which batch was current or how many were left.

Under a run whose child stands at the implementer row, the overview and `lym beam status` now draw:

- a count line, `batches: N of M done, K left`;
- one line per batch with its number, its state and its cards.

A batch's state is `waits` before it begins, `running <minutes>` while it runs, and its terminal status with the minutes it took once it ends.
A batch that needs an answer before it can go on shows `asks the parent`,
and a begun batch whose row is not running shows `stopped`.
Both implementers draw the same lines, because they read the same run-plan state.

## Design

- `runplan.Progress` turns a run-plan state into one `BatchProgress` per batch, in partition order,
  followed by any batch record the partition does not hold.
  The overview reads it through `pairImplementer`, which now also returns the state it loaded.
- `BatchState` gains `BegunAt` and `EndedAt`, both `omitempty`.
  `BegunAt` is carried across every record that replaces the batch's, so the duration covers retries and recoveries.
  A record written before the field existed falls back to `SpawnedAt`, and a missing `EndedAt` leaves the duration out.
- `BatchState.MarkTerminal` replaces the separate `Terminal` and `Status` writes in every place that ends a batch,
  in `websterengine` (`failBatch`, `RecheckFailedBatch`, `RecordBatch`, `PersistRecoveryTerminal`) and `weaverengine`.
  `runplan.CarriedBegunAt` is the shared rule for the carried start.
- A done or failed batch counts as terminal, but only a done batch counts as done, so a failed batch awaiting a retry counts as left.
- Weaver now records the status `waiting` on a batch whose attempt ended needing the parent,
  and clears it when the next attempt begins.
  Webster already sets the same status in `internal/websterengine/waiting.go`, so the overview reads one status for both.
- The implementer spec now requires every implementer to stamp a batch record's start when it begins the batch
  and its end when the batch turns terminal.
  `docs/overview.md` and the `lym batten overview` and `lym beam status` help texts describe the new lines.

## To check by hand

- Run a plan of several batches under Weaver and under Webster, and watch the overview in a batten window:
  the count line, the per-batch lines and the minutes should advance as batches end.
- Pause or stop a run mid-batch and confirm the running batch shows `stopped`.

## Merge danger

**Door:** two-way
**Blast radius:** implementers
