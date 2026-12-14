---
round: 2
entries:
  - key: viewcli-test-hand-writes-beam-config
    status: closed
    finding: F15
    reason: "ae732320b: seedHaltedRun in internal/viewcli/hubs_test.go now sets dobbyengine.AutonomyKey to beamsetting.AutonomyHalts via configengine.Set on the default layer, failing on error; the SeedBoltConfig call is gone and go vet ./internal/viewcli passes"
---
