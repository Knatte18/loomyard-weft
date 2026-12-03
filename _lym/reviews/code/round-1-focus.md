---
round: 1
focus:
  - "internal/gateslot/runlog.go (leakedOutsideAnyTest, IsLeakedProcessLine): the board entry allows a rerun when the only package-level cause is a leaked process, while the check looks for a leak line among the package's output lines. Settle what happens when those lines also carry another cause (TestMain or setup error, panic, race report, git-entry or socket finding from tmuxkit's afterRun and runCheckingGitEntries), or when a test's own output reproduces the line."
  - "internal/gateslot/runlog.go with the report renderer: settle whether the leak line reaches the failure report's output lines for a real leaked-process failure, including per-failure line limits and report cuts, and whether the argv-bearing line can be split or truncated so that recognition changes."
  - "internal/landingshed/verifygate.go (rerunTestFailure) and gateslot.FailedTestsCall: follow a whole-package rerun end to end, mixed with named tests and across tiers and guard runs. Check budget findings, verified-tree entries, stop-on-fail chaining, flaky recording and the batch chain gate. Check every other consumer of TierRunFailures for a behaviour change the entry did not ask for."
  - "internal/landingshed finalize.go, finalize_batch.go, fixerrun.go (repairedEarlier): settle whether a non-empty Judged proves that a fixer change repaired an earlier failure and that no fixer turn ran on the current one, over each way Judged gets set (including Baseline equal to HEAD) and each caller of endSpent, including the spent end inside runFixer."
  - "internal/landingshed/finalize.go (endSpent): settle whether Baseline..HEAD holds the fixer's own commits in every state that reaches the halt, including after rebaseAfterParentMerge and later commits from the parent or the operator, and whether leaving out the clause or keeping it matches the entry's second section."
  - "The refill question in the board entry: check that the decision the diff states (no refill) agrees with the code on every path and with the docs (landingshed doc.go, pattern/PATTERN-gate-slot.md Finalize bullet, which describes the same-head rerun), and that the repository's own rules ask no further doc change."
  - "_lym/landing/summary.md: check its claims against the diff, including the Merge danger door and blast radius, given that gateslot's report readers and FailedTestsCall are shared beyond Finalize."
---

Seed pass: no round has been judged yet.
The entries point at the two behaviour changes in the range, the leaked-process rerun and the spent-attempts halt reason, and at the claims made about them.
