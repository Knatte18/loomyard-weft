---
round: 1
entries:
  - key: runpusher-cut-scenario-rules-without-tier0-row
    status: closed
    finding: F1
    reason: "d4a4379d5 extracts holdWholeParentPush (called by pushParent ahead of the per-landing decision) and landingAccounted (called by prepareParent and unrecordedBlockers), each with the rows asked for; f02aa844b adds a TestRun row for a parent owned elsewhere"
  - key: loomcore-duplicates-plan-file-constant-and-pattern
    status: closed
    finding: F2
    reason: "b51a7274c deletes loomcore's PlanOverviewFile and planCardFilePattern, exports planparser.IsTopLevelPlanFile, passes it to PlanSubjectFiles from hashPlanDirectory, which compares against runplan.PlanOverviewFile"
  - key: loomcore-risk-refusals-one-test-each
    status: closed
    finding: F3
    reason: "93c3acfe2 replaces TestUnknownRiskProfile and TestRiskCapsRefusal with the one table TestRiskBudgetRefusals, keeping both exact refusal strings and the passing rows"
---
