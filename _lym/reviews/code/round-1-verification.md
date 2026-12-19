---
round: 1
entries:
  - key: slowest-tests-dropped-when-only-tests-held
    status: closed
    finding: F1
    reason: "5b20572d4: finishTierRun passes request.args to wholeSlowestTests under !run.guardStep && len(run.skip) <= len(run.held); budget.go, runlog.go, countersdoc.go and the change description match, and the budget test holds a //lym:only test under a --gate key"
---
