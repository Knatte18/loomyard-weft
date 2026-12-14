---
round: 1
entries:
  - key: farm-gate-misses-tenter-skip
    status: closed
    finding: F1
    reason: "8296168ef adds tenter does not enforce here to missingCapabilitySkip (internal/gatecli/counters.go:97) and its doc comment, with the TestJ case in TestCounters, farmdoc.go, docs/gate-farm.md and the landing summary"
---
