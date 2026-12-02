---
round: 2
focus:
  - "internal/configreg/configreg_test.go, the gate branch of TestModules_EveryTemplateKeyClassified: does wantMachineKeys match what configengine.MachineKeys returns now that gateslot classifies farm.tier_parallel as a machine key?"
  - "internal/gatecli/farmchoice_test.go, TestFarmAfterRedial: does the test write any record of another module, such as farmlisten's state, and does it still fail when farmAfterRedial stops waiting on errFarmRedialing?"
  - "internal/farmserve/serve.go, the default Dial of Run: is one candidate's dial bounded below farmlisten.RedialGrace, so an unreachable candidate cannot hold a redial pass past the grace the gate call waits?"
  - "internal/gatecli/farmchoice.go, placeTier and farmAfterRedial: is a farm request lost in the redial gap retried on the farm, including when the farm has already dialled again, and is the wait bounded by a monotonic deadline and kept off a local wait?"
  - "internal/gateslot/config.go, decodeFarmTierParallel: does an entry for an undeclared tier get the same warning and drop that a gate.tier_parallel entry gets?"
---
