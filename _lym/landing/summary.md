# TestConfigOverRealHub's hub-wide --set failures were already fixed

This change makes no code change.
The intermittent failures of `TestConfigOverRealHub`'s hub-wide `--set` steps were already fixed on the base branch.

## What failed

Two landing runs reported a failure of a hub-wide `--set` step in `internal/configcli`:
the `board` step at `b2c5896f0`, and the `fabric` step at `335cd71f2`.
Each passed on a rerun of the same head.
The cause below is the finding of the investigation of those reports; the diff itself is empty and carries no evidence for it.

## Why it failed

The write is not racing another process.
Each config write appends to the event record and commits the record together with `digest.md`.
`digest.md` lands in that commit only when the append changes the file.
The header `internal/hubevents/digestfile.go` renders prints the newest event's time in RFC 3339, to the second.
A write that falls in a later second than the event before it therefore changes the file, and a write in the same second leaves it unchanged.
A test that expected the record alone in `HEAD` failed whenever a write crossed a second boundary.

## Why nothing is left to change

`bbfccc5a6` changed the hub-wide `--set` assertions in `internal/configcli/configcli_integration_test.go`
to use `isEventRecordCommit`, which accepts the record alone or the record and `digest.md`.
That commit is titled as a research change; the test change rode inside it.
It was committed at 18:41 on the day of the failures, after the `b2c5896f0` commit (16:43) and the `335cd71f2` commit (18:34).
No failure since then is reported.

## Design decisions

- No code or test changes: the cause is the per-second digest header, and the existing `isEventRecordCommit` assertion covers both outcomes.
  No new test can fail before this change, since the fix is already on the base.

## Merge danger

**Door:** two-way
**Blast radius:** none
