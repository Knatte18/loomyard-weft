---
round: 1
focus:
  - "internal/landingshed/finalize_batch.go gateChainCommit: the new probe-pass branch returns the probe's result as the gate's verdict. Settle whether a pass of the probe can stand for a pass of the whole gate on every prefix commit bisectBatch gates, since the chain's whole gate ran on the chain tip and the prefix holds different work, and whether the probe's Status values other than passed or skipped (and a partial or filtered run) are handled."
  - "Scope against the decision record's Idea: it says that once a landing gate passed on a head, Finalize runs no other whole gate on that head, and that a passing rerun of failed tests lets the gate go on. Settle whether the diff, which touches only the bisection probe in landingshed, covers the Seen case (a failed gate, then a rerun of the failed tests that passed, then the whole gate again on the same head), or whether another call site still reruns the whole gate, such as the non-bisecting path in leadBatch, the solo path of a failed run, or a rerun after a pass."
  - "finalize_batch_test.go: the ProbePasses case now has wholeRun failing and expects no whole call, and ProbePassesWholeFails was removed. Settle whether the table still checks what its name and doc comment say, whether the removed case's coverage (a probe pass followed by a failing whole gate) is still pinned, and whether the Skipped status has a case."
  - "Comments in doc.go, finalize_batch.go and verifygate.go: settle whether the new sentences about the whole gate having passed every other test hold for every caller of the probe, and agree with each other and with the log line text, and whether the changed comment lines follow the repository's comment conventions."
---

Seed focus from reading the committed diff (4 files, bisection probe only) against the decision record's Goal.
