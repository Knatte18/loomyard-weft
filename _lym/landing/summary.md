# A recovered batch's digest keeps the renames its earlier attempts made

When a batch went stuck and a recovery strand then finished it,
the batch's persisted digest held only the recovery report's renames.
The post-batch pass had already applied the stuck attempt's renames to the later cards,
but a resumed Master's progress lines, which render the persisted digest, no longer listed them.

## What changes

- `runplan.BatchState` gains `EarlierRenames` (`earlierRenames` in the run state, omitted when empty):
  every rename the batch's earlier attempts recorded, oldest first.
- A recovery spawn fills it on the fresh record from the prior record's `EarlierRenames` and its digest's renames.
  A waiting digest's renames are left out, since no post-batch pass has applied them.
  The list therefore accumulates across a chain of recoveries.
- `PersistRecoveryTerminal` lists the earlier renames on a done, stuck or dead digest, ahead of the recovery's own.
  The terminal `recover-batch` digest the Master reads therefore lists them too.
- A failed digest now lists the renames the post-batch pass applied before the failure, as when a card was amended
  while the attempt ran.
  A failure ahead of that pass lists none.
  A batch failed again after it was recorded terminal keeps the renames its recorded digest listed.
- The Master template says the progress lines' renames cover every attempt of the batch,
  while deviations and departures remain the last recorded attempt's.

## Design decisions

- The merge is done in Go: the recovery strand is not asked to list earlier renames again.
- An old glyph that two attempts renamed is listed once, as the later one renamed it.
- The earlier renames are merged after the post-batch pass, which had already applied them on the earlier record.
- The carry-over is its own record field, so a recovery in flight holds the renames without holding a digest.

## To check by hand

- In `failBatch` (`internal/websterengine/batchfail.go`), a failed digest written after the post-batch pass
  could drop renames that pass had already applied to the later cards, so no later recovery would list them.
  Confirm that both ways of reaching it keep them:
  an attempt failed for a card amended while it ran, and a recorded batch that a later audit fails.

## Merge danger

**Door:** two-way
**Blast radius:** webster
