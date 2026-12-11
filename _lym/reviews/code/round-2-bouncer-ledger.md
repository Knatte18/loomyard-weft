---
round: 2
ledger:
  - key: skipscheck-skips-finished-finalize-runs
    rounds: [1]
    status: resolved
  - key: timing-span-maps-keep-legacy-row
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: precondition-check-on-hubs-unrecorded
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: test-message-hardcodes-row-name
    rounds: [1]
    status: resolved
---

Round 1 raised four findings. The skipsCheck design finding was fixed in round 2: the skip now applies only while Finalize has not reached the done state, and a test row covers it. The test-message NIT was fixed too. The two decision findings, the legacy row name in the timing-span maps and the partial in-flight-run precondition check, remain open as LOW holds. Rulings arbiter-r1-63a846 and arbiter-r1-eb1012 settle them, so the parent can close them.
