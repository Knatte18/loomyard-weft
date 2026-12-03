---
round: 2
focus:
  - "internal/gateslot/runlog.go, leakedOutsideAnyTest: which package-level output lines beside a leak line still let the package count as leaked, and does that match the board entry, verifygate.go and internal/landingshed/doc.go? Check any accepted line set against what the counter in internal/gatecli/counters.go keeps for a real leaked-package failure, including race reports, tmuxkit socket and git-entry findings and TestMain output."
  - "internal/landingshed (finalize.go gateAndFix, judgeFixerChange, rebaseAfterParentMerge, finalize_batch.go failAsCulprit, fixerattempts.go, fixerrun.go chargeTurn and causeAndWayForward): across fix, parent merge, further fixer turns, fix review rejection and lym loom resume, is every condition under which a spent halt names an earlier repaired failure true of the recorded attempts?"
  - "internal/landingshed/fixerrun.go causeAndWayForward, with the doc comments and internal/landingshed/doc.go that describe it: is the halt's wording true when the let-through judgement found Baseline equal to head, so the fixer committed nothing?"
  - "internal/gateslot/failedtests_test.go: do the tests over FailedTests and RerunTargets repeat each other's coverage, and does any changed test drop or loosen an assertion that existed at the review base?"
---

Each entry names a site changed in the review range and the question to settle there.
