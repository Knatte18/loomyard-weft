---
round: 1
focus:
  - "internal/shedrecipe/entries_describe_integration_test.go: does the test fail if describeEntry's swap to loomshed.NewUndoCleanGate is removed? Check that the asserted strings (`Never commit`, `put each changed file back`, no `Commit each one`) are the ones only the undo gate emits, against internal/loomshed/cleangate.go and internal/verifytree/verify.go."
  - "Test economy: the Findings assertions copy TestUndoCleanGate in internal/loomshed/cleangate_integration_test.go. Does the new test assert more of the gate's own wording than the swap needs, duplicating that test's coverage, or only what separates the undo gate from the plain clean gate?"
  - "Does the test reach the changed path: is the table the seat runner receives the one built by describeEntry's `tables` closure, and does the fake runner actually invoke it, so `GotTables[0].Gate` holds the swapped entry rather than the unswapped one from gatesCfg?"
  - "Test hygiene against the repository's testing rules: tiergate.Require(t, 1) before t.Parallel(), file naming and placement beside the HardenFix row's tier-1 test, error message form, and the header comment, per the repository's constraints document and the sibling tests."
  - "_lym/landing/summary.md: check each claim against the diff, and the Merge danger lines (`two-way`, one-word blast radius `tests`) against a diff that adds one test file only. Check that the summary names no tooling."
---

The diff adds one test file and no production code.
The decision record asks for one tier-1 test in `internal/shedrecipe` that runs `describeEntry` on a dirty worktree and checks it uses the undo clean gate.
