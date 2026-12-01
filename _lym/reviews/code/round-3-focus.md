---
round: 3
focus:
  - "internal/loomcli/parentpush_integration_test.go, every place a test makes the board module's done write fail (the DoneWrite replacement in TestParentPush, and any helper that writes board.json bytes): settle whether the failure is provoked through state the real board module reads, or written by its own writer, and whether any test edits a byte of board.json by hand."
  - "internal/loomcli/parentpush_integration_test.go, the subtests that need a failing done write: settle whether each still reaches internal/runpusher/parent.go's pass through DoneWrite and pushParent, so the on-origin skip and the non-ErrTaskNotFound error return are still exercised, and that the file mode is restored before assertions that read the board."
---

Round 2 left the done-write failure route open.
The focus restates the question without naming prior findings.
