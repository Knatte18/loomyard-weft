---
round: 1
entries:
  - key: test-waits-below-one-second-floor
    status: closed
    finding: F1
    reason: "c669a0088 and 09710e5e2 floor TestWait, drainWhen/DrainWait and lymfarm -test-backoff at one second with a warning, the pair's drain wait reads the floored TestWait, and farmTestWait is 1s."
---
