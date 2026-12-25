---
round: 2
focus:
  - "Tests of unfixable verify causes and failed steps (internal/weaverengine/run_test.go and any tier1 file of that package, internal/gatecli's TestFailedRunLabel): does any test added or changed by the diff hand-write output, records or config that another module produces (PATTERN-test-stand-ins), and would each assertion fail if unfixableCause or failedStep in internal/weaverengine/failedstep.go, or the label internal/gatecli prints, were broken?"
  - "Batch gate end of attempt (batchGateClosure in internal/weaverengine/strand.go, classifyAttempt, runBatch in run.go, resumeAttempt in resume.go, nextAttemptRung): when the baseline parent merge conflicts or is refused, what verdict and next step follow for each report status, on a first arrival, a later arrival and a resume, and do docs/overview.md and the batch prompt say the same?"
  - "Report head after a parent merge (reportAfterMerge in internal/weaverengine/strand.go, reconcileReportHead and checkRecordable in record.go, PostBatchChecks): which head_sha does the session end up reporting, with and without a further commit, and does the delta from the batch's start commit to it include changes that came from the parent?"
  - "Shortage against real failures (unfixableCause in internal/weaverengine/failedstep.go, failedOnShortage in internal/gatecli/tierrun.go, faultedOnFarm in internal/gatecli/farmfault.go): for a failed verify whose log holds a shortage marker, does each mix of test failures, package failures and no parsed failure reach the intended outcome (fixer with the failing tests named, or halt)?"
---

Each entry names a place the fixes are likely to touch and the question to settle there.
