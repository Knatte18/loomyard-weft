# Write arbiter records and the decision record whole, never in place

Two run records were written with a truncating `os.WriteFile`.
A kill or a full disk between the truncate and the write left the file empty or partial.
Both now go through `fsx.AtomicWriteBytes`, which writes a temp file in the same directory and renames it over the target,
so the file holds either the prior bytes or the new bytes in full.

## Arbiter records

`writeArbiterJSON` in `internal/loomengine/arbiter.go` writes every arbiter JSON record: `attempt.json`, the envelope and the in-flight marker.
`internal/shedarbiter/call.go` rewrites an existing `attempt.json` when it extends the deadline and when it records a started arbiter.
`ListArbiterAttempts` refuses an attempt directory whose `attempt.json` cannot be read, since the attempt count is the spawn budget.
A torn `attempt.json` therefore failed every later arbiter call, hold read and driver wiring read of the run until the directory was deleted by hand.
`writeArbiterJSON` now writes through `fsx.AtomicWriteBytes`, which also creates the directory, so the separate `os.MkdirAll` is gone.

## Decision record

The decision verb's `writeRecord` dependency and `restoreRecord` in `internal/loomcli/decision.go` both rewrote the record in place.
A failed write's rollback used the same call, so an interrupted rollback lost both the new and the prior text from the working tree.
Readers that do not take the decision lock could read the torn file as an empty or broken record.
Both now write through `fsx.AtomicWriteBytes`, as `discussionrecord.go` already does for the same kind of record.

## Design decisions

- `decision.go` sits at its line-count ceiling, so the new import is offset by folding `decisionParentUnresolved`'s two-line doc comment into one line, with no change in meaning.
- The tests pin the behaviour a reader depends on: a reader holding the file open across a rewrite still reads the whole prior record.
  An in-place truncating write fails that check, since the open handle then reads the new bytes.
- `prompt.md` and the empty applied and overridden marks keep their plain writes.
  No reader fails on a torn copy of them the way `ListArbiterAttempts` fails on a torn `attempt.json`.

## Tests

- `TestArbiterAttempts` gains a subtest that rewrites `attempt.json` with an extended deadline and checks that a reader opened before the rewrite decodes the prior deadline, while `ReadArbiterAttempt` returns the new one.
- `TestRestoreRecordReplacesTheFileWhole` checks the same property for `restoreRecord`.

## Merge danger

**Door:** two-way
**Blast radius:** loom
