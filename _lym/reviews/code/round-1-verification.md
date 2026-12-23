---
round: 1
entries:
  - key: junit-build-failure-closed-as-farm-fault
    status: closed
    finding: F1
    reason: "44ced5553 and 3ed2ba3c1: runFarmAttempt sets tierResult.failedWithoutResults for a failed command with no results file (crash, shortage, guard and cap stops excepted), faultedOnFarm returns false for it so it counts as judged, and the doc comment, docs/gate-farm.md and tier0 cases cover it"
---
