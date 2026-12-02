---
round: 2
focus:
  - "internal/websterengine/verifygate.go (the readOutput closure and every LogTail the gate writes) and internal/weaverengine/verify.go (runVerify's failureReport call): settle whether a verify cold fixer's report can still carry the gate's closing budget line, which begins `budget findings: `, when a mixed result's failure names no test; the bound is that a cold fixer handed a mixed result gets only the test failures."
  - "internal/landingshed/finalize_batch.go bisectBatch and its `case result.BudgetOnly()` branch, with internal/loomcli/finalize_queue_integration_test.go TestFinalizeQueue_BisectsAFailedBatch: settle whether a test reaches the branch on a budget-only prefix, so that a break would not set a failed outcome on another run's queue entry or spawn a fixer."
  - "_lym/landing/summary.md: settle whether its Design decisions claim about what Webster's and Weaver's fixers read, and its Merge danger Door and Blast radius lines, match every verify gate site the diff changes (Webster and Weaver gates, the darn and burler row gates, `lym webster verify`, the gatecli card fixer, landing rows)."
  - "internal/webstercli/verify.go file header and Long help, and internal/verifytree/verify_crash_integration_test.go TestVerify_ReadsTheRunnerCrashAndTimeoutLines: settle whether the docs name the budget-only refusal and whether the BudgetOnly assertion compares against an independent literal."
---

Round 2 targets the code as the branch's fix commits leave it.
