---
round: 2
focus:
  - "Fabric's test code size: measure `git diff --numstat 42dbd22ee6018b107339fca2881c9ffb8da5d901..HEAD` over the test files of internal/fabricengine, internal/fabriccore and internal/fabriccli. Does the net figure meet the decision record's added entry on test cuts and its acceptance criterion?"
  - "Test cuts against coverage: for any test or table row removed from internal/fabricengine or internal/fabriccore, does a remaining test hold the same rule, including engine reads, error mapping, mutation entries and effects?"
  - "internal/fabricengine/pull.go, pullSteps.replay, pullSteps.readWeftDirty and Fabric.runPull: after a replay refused as dirty, under which locks are the weft's dirty paths read, compared with the base's settleUnmovedWeft, and is every lock released on every path?"
  - "internal/fabricengine/pushclassified.go (pushClassified, pushJob.sleep) with judgeRetry in internal/fabriccore/pushside.go and outcomeClassOf in internal/fabricengine/executor.go: when a retried push is refused over an unsupplied seam, who decides that the loop stops, what is waited on and logged, and which test would fail if that behaviour broke?"
  - "Core table coverage in internal/fabriccore/reconcile_test.go, pull_test.go and boltpull_test.go: does each verdict and failure branch of the reconcile pair walk, the pull records verdict reads and the hub pull's BeamsErr have a row, as the acceptance criteria ask?"
---

The entries name where the fixes of this round are expected to land; each is a question to settle from the code as it stands.
