---
round: 1
ledger:
    - key: test-waits-below-one-second-floor
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised one finding, F1, mapped to `test-waits-below-one-second-floor`.
The farm listener's drain wait, the farm server's dial loop and the pair's wait for a replaced listener's drain accept sub-second test waits, against the one-second floor of `PATTERN-daemon-wakeups`.
The fix floors every test wait at one second and re-measures the change description's after figures.
