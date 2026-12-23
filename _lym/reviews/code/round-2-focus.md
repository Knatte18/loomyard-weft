---
round: 2
focus:
  - "docs/research/no-fake-other-modules.md and docs/research/test-cut-fault-study.md, each with its entry in docs/research/README.md: do the status and outcome of each match what the diff does to the stand-ins and additions the study names, as PATTERN-research-preamble requires, and do study and index entry agree?"
  - "internal/fabriccli/anchor_test.go, the wait case of TestChangeAnchor and anchorFake.deps: would the test fail if moveAnchor ignored a dobby's pass in flight, and would it fail if it ignored a view action in flight?"
  - "internal/fabriccli/anchor_test.go, anchorFake and TestChangeAnchor: does a kept test show that the anchor move applies nothing when the pass read, AcquireParentLock or EndDobbies fails?"
  - "internal/fabriccli/remove_test.go, TestRemover: does a kept test show that a run with the ended verdict, from the reconcile report or from a local done reading with the worktree gone, is removed locally and leaves the board claim and origin alone?"
  - "_lym/landing/summary.md: do its statements about which kept test covers each deleted one (the TestCommand_RefusesBeforeAnyHubWork row in particular), what was run, the cases kept beyond the planned list and the test-line figure match the tree as it now stands?"
---
