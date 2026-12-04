---
round: 2
focus:
  - "internal/gatecli/farmchoice.go (the wait loop, machineWait, endWait, weighMachines) and the local-grant branch of placeRun in internal/gatecli/farmroute.go: on each way a run ends up on this machine, including a local grant arriving as the wait moves to the farm, the farm going down mid-wait and an unread local pool, do the recorded placement, its cause and weighing, and the stderr line state what decided it?"
  - "internal/gatecli/farmroute.go runFarm and rerunAfterFarm with writeRecord in internal/gatecli/run.go: does each written run record, for a farm attempt and for its local rerun, name the machine that run took its slots on, as the PlacementRecord.Machine comment in internal/gateslot/chooser.go describes?"
  - "internal/gateslot/chooser.go ChooseMachine, pickMachine, localWait, farmWait, Placement.Record and ChoiceRecord: can a later reader of the record alone recover the pick, as the amended board entry asks?"
  - "internal/gatecli/farmroute_integration_linux_test.go TestRunFarmFallsBackAndRerunsLocally, internal/gatecli/farmchoice_test.go and internal/gateslot/chooser_test.go TestChooseMachine: would breaking the placement Info line, the record's placement field or a weighing figure fail a test, are the expected values independent of the code under test and of the wall clock, and is any case held twice?"
  - "internal/gatecli/test_integration_test.go TestGateTest_TimeoutsOrphansAndSignalsLeaveNoProcessOrSlot, whose tier-timeout unit commit 72e1b0aca lengthens: does the amended board entry or _lym/landing/summary.md account for the change, and does the test still check what its name says?"
---

The entries follow the placement record across its paths and the tests that hold it.
