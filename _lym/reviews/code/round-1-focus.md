---
round: 1
focus:
  - 'internal/gatecli/farmdotnetumask_integration_linux_test.go, the new failure report, read against the paths that rerun a farm attempt on this machine (internal/gatecli/farmroute.go and its callers of rerunAfterFarm): for each rerun cause, does the printed records list hold the farm attempt''s own record as the decision record''s added entry asks, and does the printed gate output name the cause? Check the new comment and the claims in _lym/landing/summary.md against the same paths.'
  - 'internal/gatecli/farmdotnetumask_integration_linux_test.go with the rig.gate helper in farmdotnet_integration_linux_test.go: which ways of this test failing reach the new report, and which stop earlier in the helper? Settle whether what each prints meets the added entry''s ask for the gate call''s output and the farm attempt''s record.'
  - 'Commit messages of the review range against the rubric''s Root cause of a bug fix section, read with the amended board entry including its added No test seam entry: does the range owe a Root-Cause trailer, and does it carry what it owes?'
  - '_lym/landing/summary.md: check each factual claim against the diff and the code, including the list of rerun causes, the sibling test comparison, the reason given for adding no skip, and the Merge danger door and blast radius.'
---

Seed focus for round 1.
The range changes the failure report of one tier test and keeps its assertion.
