---
round: 1
entries:
  - key: d9-loop-lock-rules-lose-only-test
    status: closed
    finding: F1
    reason: "No fix commit yet; the uncommitted weft diff of decision-record.md rewrites D9 to keep all three rules as loop-flow steps under a 400 ms wait and about 100 ms hold, and its D9 acceptance criterion requires them."
  - key: d9-wait-field-zero-value-unstated
    status: closed
    finding: F2
    reason: "No fix commit yet; the uncommitted weft diff of decision-record.md states in D9 and its acceptance criterion that the zero value waits lock.ProbeGrace and internal/beamcli/dobbydeps.go leaves it unset."
---
