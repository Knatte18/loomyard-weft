---
round: 2
focus:
  - "docs/research/bug-hunt-runs.md and the bug-hunt-runs entry in docs/research/README.md: does the preamble's status and outcome, and the index entry's Outcome line, now say that the arbiter-attempt-torn-record and decision-record-inplace-write notes were acted on (records written through an atomic replace) while the rest of the study stays open, and do the two texts agree as PATTERN-research-preamble and cmd/lym/researchpreamble_test.go require?"
  - "internal/loomengine/arbiter_test.go TestArbiterAttempts (the subtest that rewrites attempt.json) and internal/loomcli/decision_test.go TestRestoreRecordReplacesTheFileWhole: does either test still hold the record open while fsx.AtomicWriteBytes renames over it, which fails on Windows, and would each test still fail on Linux if the write were reverted to an in-place os.WriteFile?"
  - "The writeRecord closure in newDecisionDeps (internal/loomcli/decision.go), used by the replace verb: is a revert of it to a truncating os.WriteFile caught by some test, or is the gap recorded in the decision record, for example under a No test seam entry?"
---

All three entries restate the sites round 1 raised so a fresh reviewer can check each one directly.
