---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/shedrecipe/entries_describe_integration_test.go:60
    summary: The test asserts more of the undo gate's wording than the swap needs, repeating TestUndoCleanGate's assertions on "a.txt" and "put each changed file back".
    fix: "In TestDescribeEntry_CleanGateAsksToUndoAStrayEdit, change the want list at line 60 from {\"a.txt\", \"Never commit\", \"put each changed file back\"} to {\"Never commit\"}, and keep the \"Commit each one\" absence check at line 65 unchanged. Read but unrun: with the swap removed, NewCleanGate's findings come from verifytree.UncommittedFindings (internal/verifytree/verify.go:356), which lacks \"Never commit\" and holds \"Commit each one\", so the narrowed test should still fail."
---

### [NIT] New test repeats the undo gate's own wording checks

**Location:** `internal/shedrecipe/entries_describe_integration_test.go:60`

**Issue:** The test exists to show that `describeEntry` swaps in `loomshed.NewUndoCleanGate`.
Two checks separate the undo gate from the plain clean gate: the presence of "Never commit" and the absence of "Commit each one".
The "a.txt" and "put each changed file back" assertions repeat `TestUndoCleanGate` (`internal/loomshed/cleangate_integration_test.go:95-99`),
and "a.txt" appears in the plain gate's findings too, so it separates nothing.
A rewording of the undo gate would then break two tests instead of one.

## Holistic review

The diff adds the one tier-1 test in `internal/shedrecipe` the board entry asks for, with no production change.
The test reaches the changed path: `shedfake.SeatRunner.Run` records the table built by `describeEntry`'s `tables` closure (`internal/testkit/shedfake/shedfake.go:388`), so `GotTables[0].Gate` holds the swapped entry.
Removing the swap makes the gate `NewCleanGate` (`internal/shedrecipe/entries_gate.go:198`), whose findings fail the test's checks.
`tiergate.Require(t, 1)` precedes `t.Parallel()`, and the file's placement and header follow `entries_harden_integration_test.go`.
Every claim in `_lym/landing/summary.md` holds against the diff.
Its `two-way` door and `tests` blast radius fit a diff that adds one test file, and it names no tooling beyond the repository's own subjects.
