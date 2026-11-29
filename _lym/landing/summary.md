# A recovered batch's digest keeps the renames its earlier attempts made

When a batch went stuck and a recovery strand then finished it, the batch's persisted digest held only the recovery report's renames.
The post-batch pass had already applied the stuck attempt's renames to the later cards,
but a resumed Master's progress lines, which render the persisted digest, no longer listed them.

## What changes

- `runplan.BatchState` gains `EarlierRenames`: every rename the batch's earlier attempts recorded, oldest first.
- A recovery spawn fills it on the fresh record from the prior record:
  the prior record's own `EarlierRenames`, then its digest's renames.
  A waiting digest's renames are left out, since no post-batch pass has applied them.
  The field therefore accumulates across a chain of recoveries: stuck fork, stuck recovery, done recovery.
- `PersistRecoveryTerminal` lists those renames on the terminal digest ahead of the recovery's own.
  An old glyph both name is listed once, as the recovery renamed it.
  The earlier renames stay out of the post-batch pass, which already applied them on the earlier record.
- The Master template now says the progress lines' renames cover every attempt of the batch,
  while deviations and departures remain the last recorded attempt's.
  The recovery prompt carries no rule telling the strand to re-list earlier renames, so the merge is done in Go.

## Design decisions

- The carry-over is a dedicated record field rather than the prior digest itself.
  A fresh recovery record holds no digest while in flight, and the prior digest also carries a status, reasons and a need that other reads of an in-flight record must not see.
- A failed digest, written when a recovery's report is rejected, lists no renames, as before.
  The record keeps `EarlierRenames` through that failure, so the next recovery still carries them.

## Tests

`TestRecoverBatch_DigestKeepsEarlierAttemptsRenames` seeds a stuck fork record with one rename,
then drives a stuck recovery reporting a second rename and a done recovery that renames the first old glyph again.
It checks that the stuck recovery's digest lists both renames and that the done recovery's digest lists the second rename and the re-rename, the first rename's old entry dropped.
On the code before this change each digest lists only that recovery's own rename.

## Merge danger

**Door:** two-way
**Blast radius:** webster
