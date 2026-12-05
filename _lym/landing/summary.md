# Test that describeEntry swaps in the undo clean gate on a dirty worktree

`TestUndoCleanGate` covers the undo clean gate alone and the recipes' gate names.
No test showed that `describeEntry` replaces the Describe row's `clean` gate with the undo variant when the worktree is dirty.
The lead never commits, so a plain clean gate that tells it to commit leftover edits would be wrong for this row.

This adds `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit` in `internal/shedrecipe/entries_describe_integration_test.go`, an integration test that runs over a git repository.
It makes a git repository with one committed file, edits that file, and runs `describeEntry` with a `clean` gate of 3 attempts.
It then checks the table the seat runner received:

- The table holds one gate entry, named `clean`, with 3 attempts.
- Running that gate reports the worktree as not passed.
- Its findings contain "Never commit" and do not contain "Commit each one".

The change adds only the test file; no production code changes.

## Design decisions

The test asserts only the undo gate's own wording, so a later rewording of the shared clean-gate text does not break it.
It runs in parallel with the other tier-1 tests and keeps all state in its own worktree.

## Merge danger

**Door:** two-way
**Blast radius:** shedrecipe
