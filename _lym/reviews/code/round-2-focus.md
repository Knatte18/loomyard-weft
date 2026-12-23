---
round: 2
focus:
  - "internal/landingshed/finalize_recheck_test.go, the subtest \"a landing that ends in an error frees the lock\": does the call take the parent lock before it errors (Call runs mergeUnlocked, whose owner check calls Deps.Reconcile with no lock, before landUnderLock), and would the subtest fail if an errored landing kept the lock?"
  - "Fixer attempt record writes in internal/landingshed (fixerrun.go, aheadalign.go, runFixer in finalize.go): is each of these held by a kept test that would fail without the write: an escalate gives its turn back, a fixer or fix review session that fails to start gives its charge back, and a fixed end clears the pending fix review?"
  - "recordFailure in internal/landingshed/verifygate.go, and the fixer and fix review report copies written by fixerrun.go and fixreview.go: does a kept test hold that a failure which writes no landing failure record removes an earlier one, and that each turn's report copy is kept under Deps.KeptDir without replacing another?"
  - "Finalize.Call paths in internal/landingshed: does a kept test drive each of these through Finalize: the halt of a paused parent lock wait that also spends the pause (lockEnding in stuck.go), the escalate reason's prefix when Deps.EscalateJudgedFirst is set, and a run landed by another run's batch during its pre-verify (landedWhilePreVerifying), which must run no fixer?"
  - "Loosened-Check trailers of the commits in 74737dc4647e54af2c9c133ce1bcc7a27da645cd..HEAD and the section \"What is removed with nothing in its place\" of _lym/landing/summary.md: does each removed check appear, does each named cover exist and hold the same thing, and do the figures and the list of kept tests match the tree?"
---

The entries point at the places where the test cut has to be checked against what is left holding each behaviour.
