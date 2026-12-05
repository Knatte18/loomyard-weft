```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens on the one test file the diff adds.

**Each critical behaviour and the test that would catch its break**
- `describeEntry` replaces the row's `clean` entry with `loomshed.NewUndoCleanGate` (`internal/shedrecipe/entries_describe.go:39-44`), so the Describe lead is never told to commit a stray edit after code review.
  - The new `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit` covers it (`internal/shedrecipe/entries_describe_integration_test.go:25-68`).
  - If the swap is removed, `resolvePlainGateClosure` puts back `loomshed.NewCleanGate` (`internal/shedrecipe/entries_gate.go:198`).
  - That gate's findings come from `verifytree.UncommittedFindings` (`internal/verifytree/verify.go:356`). They hold "Commit each one…" and neither "Never commit" nor "put each changed file back", so the test's checks at lines 60-67 fail.
- The swapped gate reaches the table the seat runner receives, ahead of the table's own entries (`entries_describe.go:59-66`).
  - The new test covers it: it reads `fake.GotTables[0].Gate` (test:45-51), and `shedfake.SeatRunner.Run` records the table that the `tables` closure built (`internal/testkit/shedfake/shedfake.go:388`).
  - The ordering ahead of the table's own entries is already pinned by `TestDescribeEntry_HappyPath` (`entries_describe_test.go:107-110`).
- The undo gate's own wording and pass/fail logic are pinned by `TestUndoCleanGate` (`internal/loomshed/cleangate_integration_test.go:79-103`). The diff does not change them.

**Narrow tests a broad test could hold:** none.
- The new test needs a git repository, so it runs at tier 1. `TestDescribeEntry_HappyPath` is tier 0 and runs without git, so it cannot hold the new case.
- The new test sits in its own `_integration_test.go`, the same arrangement as `entries_harden_integration_test.go`.

**Findings**
1. NIT, consistency, `internal/shedrecipe/entries_describe_integration_test.go:60`. The test asserts more of the undo gate's wording than the swap needs.
   - The swap is separated by two checks: the "Never commit" assertion and the absence of "Commit each one".
   - The "a.txt" and "put each changed file back" assertions repeat `TestUndoCleanGate`'s assertions (`internal/loomshed/cleangate_integration_test.go:95-99`).
   - "a.txt" also appears in the plain gate's findings, so it does not tell the two gates apart.
   - A rewording of the undo gate would break two tests instead of one.
   - Fix: keep only "Never commit" and the "Commit each one" absence check.

Tool calls: none. Everything I needed was already in context. I created no throwaway repositories.
