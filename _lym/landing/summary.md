# Count the sync field from the oldest owed push, not the last clear time

The status bar's sync field counted minutes from `clear.json`, the last moment no push-ledger entry was owed.
While several runs are active, some target is nearly always owed, so the hub may not reach that moment for a long time.
In one case the field read 1401 minutes although the board's pushes were succeeding.
The field now counts how long the oldest work still owed has waited, which takes two changes.

## The sync field counts from the oldest owed work

The new `pushledger.Entry.OwedSince` returns the earlier of an entry's `FirstOwed` and its oldest landing's `At`.
`pushledger.SyncStatus` counts the minutes from the earliest such date across the owed entries.
The interval part of the field is unchanged.

## A landed push moves the entry's first-owed time forward

`runpusher`'s `markOwed` sets `FirstOwed` only when the entry has none.
A target that gains commits while it pushes stays ahead, so its entry kept the time it first fell behind.
This is the normal state of the board while runs go.
`recordAttempt` now sets `FirstOwed` to the attempt's due time when the push lands.
The push carried every commit made before that time, so whatever is still owed afterwards is no older.
Commits made between the due time and the push's tip read also went with the push,
so the new `FirstOwed` can be slightly early, never late.
`nextDue` decides as before, since a landed push already set `LastAttempt` to the same time.

The dobby push summary uses `Entry.OwedSince` for each owed line too, so those lines agree with the field.
The summary's owed period still only moves earlier,
so a board that stays owed past the threshold is still reported once, even while its pushes land.

## The hub-wide clear time goes

Nothing reads the clear time any more:

- `pushledger.Update` no longer writes `clear.json` and loses its `now` argument, and `LastClear` is deleted.
- `Update` now reads only the entry it changes, so another entry that does not parse no longer fails the write.
- `runpusher.RecordLanding` and `runpusher.PruneLedger` lose their time argument, and callers follow.
- Existing ledgers still hold a `clear.json`, so the entry reads keep skipping that file name.

A binary built before this change still reads `clear.json` for its sync field.
While such a binary runs, or after a revert, that field can count from a stale time until such a binary writes the file again.

## To check by hand

- The dobby's owed line (`internal/dobbyengine/pushsummary.go`) now dates an entry by a landing older than its `FirstOwed`.
  No dobby test covers that case.
- Check whether an older binary reading a stale `clear.json` justifies the one-way door and the radius `pushes` below.

## Merge danger

**Door:** one-way
**Blast radius:** pushes
