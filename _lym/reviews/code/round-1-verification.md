---
round: 1
entries:
  - key: lower-tiers-find-no-baseline
    status: closed
    finding: F1
    reason: "c55b4f23a: ratchet.go baselineOf falls back to the lowest covering tier built from cfg.Tiers in newRatchetPolicy; doc.go and PATTERN-test-speed state the bound, TestBudgetJudgment has the covering-tier row."
  - key: partial-runs-lower-baseline
    status: closed
    finding: F2
    reason: "c55b4f23a: ratchet.go addMeasurement drops packages named by result.toolSkips and keeps nothing when len(run.skip) > len(run.held); doc.go states the bound, TestBudgetJudgment has the skip row."
  - key: sleep-sampling-noise-fails-unchanged
    status: closed
    finding: F3
    reason: "c55b4f23a and 80d2ebd0a: gateslot.SleepSlack is the sleep floor and the lowering threshold in lowerCounts; checkBudget re-runs touched packages past a baseline and confirmed() keeps only measures past their allowance in both runs."
  - key: baselines-settle-before-landing
    status: closed
    finding: F4
    reason: "c55b4f23a and 80d2ebd0a: a passing finalize call only keeps a pending measurement (KeepMeasurement); recordLanding in finalize_record.go calls SettleBaselines ahead of its nil-deps return, with batch members, and SettleMeasurement folds it and ends the rises."
  - key: trace-env-overwrite-zeroes-git-census
    status: closed
    finding: F5
    reason: "d286d5edf: costkit.Start leaves a non-empty GIT_TRACE2_EVENT and opens no socket, Report then prints no line, end unsets only what Start set, and the package doc says so."
---
