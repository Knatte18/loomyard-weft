# Write arbiter records and the decision record through an atomic replace

Two records of a run were written with a truncating `os.WriteFile`,
so a kill or a full disk between the truncate and the write left the file empty or partial.
Both now go through `fsx.AtomicWriteBytes`, which writes a temp file in the same directory and renames it over the target.
A reader sees either the prior record or the new one, never a torn one.

## Arbiter records

`writeArbiterJSON` in `internal/loomengine/arbiter.go` writes `attempt.json`, the envelope and the in-flight marker,
and `internal/shedarbiter/call.go` rewrites an existing `attempt.json` through it when it extends the deadline or records a started arbiter.
`ListArbiterAttempts` refuses any attempt directory without a readable `attempt.json`, since the attempt count is the spawn budget,
so a torn attempt record made every later arbiter call, hold read and driver wiring read of that run fail until someone deleted the directory by hand.
The helper now calls `fsx.AtomicWriteBytes`, which also creates the parent directory, so its own `os.MkdirAll` is gone.

## Decision record

In `internal/loomcli/decision.go`, the `writeRecord` closure that `newDecisionDeps` wires for `lym loom decision replace` rewrote the record in place.
The replace verb's own rollback writes the prior bytes back through the same closure, and `restoreRecord`, which the other restore paths use, did the same.
A kill mid-write left the working-tree record empty or partial, and a failed rollback lost both the new and the prior text.
Readers that do not take the decision lock could also read a half-written record.
Both now call `fsx.AtomicWriteBytes`, as `discussionrecord.go` already does for the same kind of record.

`decisionParentUnresolved`'s doc comment is folded to one line with no change in meaning, to keep `decision.go` within its file-length ratchet.

The `bug-hunt-runs` study's preamble outcome and its entry in `docs/research/README.md` now name these two notes as fixed.
The study stays `status: open`.

## Design decisions

- A rewritten file is created by `os.CreateTemp`, so it now has mode `0600` where the old write kept `0644`.
  Every reader runs as the same user and git tracks only the exec bit, so nothing observes the change.
  The other `fsx.AtomicWriteBytes` callers already leave `0600`.
- A kill between the temp file's creation and the rename leaves a `.tmp-` file beside the record.
  The attempt directories are staged wholesale with the run's records, so such a file could be committed there; it breaks no read, since readers open only `attempt.json`.
- The new tests check the swap with `os.SameFile` on stats taken before and after the write:
  a subtest of `TestArbiterAttempts` for `writeArbiterJSON`, and `TestRestoreRecordReplacesTheFileWhole` for `restoreRecord`.
  Each fails when the write is reverted to `os.WriteFile`.
  The `before` stat comes from a handle closed before the swap, because on Windows a path stat reads the file ID only at compare time, after the rename.
- No test reaches the `writeRecord` closure in `newDecisionDeps`: the replace verb's tests run on `decisionFake`, and reaching the real closure needs a hub fixture.
  The gap is accepted, although the closure carries both the replace verb's write and its rollback:
  it is one line calling `fsx.AtomicWriteBytes`, the call `TestRestoreRecordReplacesTheFileWhole` pins through `restoreRecord`.

## To check by hand

- Run `TestArbiterAttempts` and `TestRestoreRecordReplacesTheFileWhole` on Windows.
  They have not run there.
  Confirm the handle-based `before` stat makes `os.SameFile` report a new file after the rename, and that the rename succeeds once the handle is closed.
- Confirm the `outcome` in `docs/research/bug-hunt-runs.md` and the bug-hunt-runs `Outcome:` line in `docs/research/README.md` read the same and match the study's notes.
  They name only the two notes this change fixes, since other notes of the study are already fixed on `main`.
- Confirm the `writeRecord` closure in `newDecisionDeps` (`internal/loomcli/decision.go`) calls `fsx.AtomicWriteBytes`, since no test reaches it and both the replace verb's write and its rollback depend on it.

## Merge danger

**Door:** two-way
**Blast radius:** loom
