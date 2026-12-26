---
round: 2
focus:
  - "The verify budget against farm pauses: in internal/loomshed/verifygate.go (NewVerifyGate, where site.FarmWait is set and the budget clock is armed around verifytree.Verify) and internal/loomshed/verifybudget.go, does time paused for the farm count against darn.verify_budget_min, can the over-budget notice to the run's parent be sent or used up because of a farm outage, and are the timer and clock state right after several pauses, after a Sleep that returns an error, with the budget off and with a nil farmWait?"
  - "Text against behaviour for the farm wait: check docs/gate-farm.md on the four-hour pause limit (the code counts it per verify call), contracts/specs/loom-status-spec.md on the waiting renderings produced by verifyWaiting in internal/loomcli/reviewstatus.go, and the doc comments of VerifyRunning (internal/battencli/dobbynotice.go), agentActivityFor (internal/loomcli/looparm.go), readAgentActivity (internal/battencli/wire.go), VerifyBudget.Limit and NewVerifyGate. Does each statement match what the code does?"
---
