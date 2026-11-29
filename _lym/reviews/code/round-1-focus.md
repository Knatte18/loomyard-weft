---
round: 1
focus:
  - "internal/battencli: the answer key asks for the other subtests and tests that reach a Bolt replay to be checked for the same missing boardkit.InstallReplay. Settle from the code paths whether any test or subtest there, such as the remaining subtests of TestBattenIntegration_GoneTaskWorktree (including table-driven ones) and tests under other build tags, reaches a replay without registering one itself."
  - "readopt_integration_test.go, ALandedPairIsRestoredFromItsArchiveTagAndReadopted: settle whether the added registration covers every replay the subtest reaches, and whether its process-wide, once-only effect changes what any parallel sibling checks."
  - "_lym/landing/summary.md and the commit message: check each claim against the diff and the current code (the run-alone failure, the sweep of the other tests and what it skipped, the sibling named as precedent), and whether the Root-Cause trailer names the defect the fix removes."
  - "_lym/landing/summary.md: check the Merge danger door and blast radius against a test-only diff, and whether any wording names the tooling that wrote the change rather than a subject the repository itself holds."
---

The diff is a single added line in one integration test, so the open questions are mostly about completeness of the sweep and the accuracy of the written account.
