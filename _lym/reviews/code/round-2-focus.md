---
round: 2
focus:
  - "docs/research/test-cut-fault-study.md (preamble) and the test-cut-fault-study entry in docs/research/README.md: this change applies the study's two additions (a fifth risk, and refusals judged once per verb) to the test cut of internal/pairteardown. Do the preamble's status and outcome and the index entry's outcome agree with each other and with PATTERN-research-preamble?"
  - "internal/pairteardown/teardown_integration_test.go, the step EachHeldLockRefusesAParkedPair: for each of the run lock, loop lock and Go driver lock, would the assertion fail if probeQuiet in internal/pairteardown stopped reading that lock, given that a later check can return the same sentinel error?"
  - "internal/pairteardown/runread_test.go, TestReadRun: ReadRun reads both the Land and Worktree-Teardown rows as past the parent merge. Does a kept test fail if either row name is dropped from that test in ReadRun?"
  - "internal/pairteardown/originseams_test.go and teardown_test.go: is there a kept test that a held teardown or records write lock (fabricengine.ErrPairBusy) comes back through the origin seam's Teardown as busy on a lock, and that a failed end of the drift capture job stops both Run and EndForCancel before the session ends?"
  - "internal/pairteardown archive.go, pullrequest.go and runmail.go: after the test cut, does any injection point remain in production code that no kept test varies, and does any comment still describe a removed one?"
  - "_lym/landing/summary.md: do the test-line, production-line and git-call figures, the list of kept rows and the list of production code changes match the committed tree, and was each measured figure taken on that tree?"
---
