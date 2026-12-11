# Count the sync field from the oldest owed push, not the last clear time

The status bar's sync field counted minutes from `clear.json`, the last moment no push-ledger entry was owed.
While several runs are active, some target is nearly always owed, so the hub never reached that moment.
The field kept growing (1401 minutes in one case) even though every push landed.
Two defects caused this, and this change fixes both.

## The sync field counts from the oldest owed work

`pushledger.SyncStatus` now takes the earliest of each owed entry's `FirstOwed` and its landings' `At` times.
It counts the minutes from that date, so the field falls back as soon as the push of the oldest work lands,
even while other work stays owed.
The interval part of the field is unchanged.

## A landed push moves the entry's first-owed time forward

`runpusher`'s `markOwed` sets `FirstOwed` only when the entry has none.
A pusher that pushes while new commits keep arriving stays ahead, so the entry kept the `FirstOwed` from when the target first fell behind.
The `KindBoard` target gains a commit every few seconds while runs go, so its `FirstOwed` could be a day old with every push landing.
`recordAttempt` now sets `FirstOwed` to the attempt's due time when the push lands.
The push carried every commit made before that time, so whatever is still owed afterwards is no older.
That time comes slightly early: commits made between the due time and the push's tip read went with the push.
So the field may over-report by a few seconds, but it never under-reports.
The pusher's due-time and max-age rules read the same values as before for every existing case.
The dobby push summary reads `FirstOwed` as each branch's owed-since time.
For the same reason, it no longer reports a target that keeps landing pushes as owed since its first fall behind.

## The hub-wide clear time goes

No code read the clear time any more.
`pushledger.Update` therefore no longer writes `clear.json` and loses its `now` argument, and `LastClear` is deleted.
`runpusher.RecordLanding` and `runpusher.PruneLedger` passed a time only to `Update`, so they lose theirs.
The callers in `battencli`, `beamcli`, `boardengine`, `fabriccli`, `loomcli`, `pairteardown` and their tests drop the argument.
Ledgers on existing machines still hold a `clear.json`, so the ledger's entry reads skip that file name, as they skip `milestone.json`.

## Tests

- `TestSyncStatus` has new rows. In one, the work still owed is newer than the last empty ledger. In another, an entry's landing is older than its `FirstOwed`.
- `TestRun` has a new row for a push that lands on the board key while the target stays ahead. It checks that `FirstOwed` moves to that attempt.
- `TestUpdate_KeepsTheClearTime` is gone along with the clear time. `TestEmptyHub_ReadsAsAnEmptyLedger` checks that a leftover `clear.json` reads as no entry.

## Merge danger

**Door:** two-way
**Blast radius:** pushledger
