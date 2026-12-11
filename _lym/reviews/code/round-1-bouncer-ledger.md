---
round: 1
ledger:
  - key: skipscheck-skips-finished-finalize-runs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: timing-span-maps-keep-legacy-row
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: precondition-check-on-hubs-unrecorded
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: test-message-hardcodes-row-name
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four findings. The gating one is F1: a finished run now stands at Finalize/done, so skipsCheck skips the pre-push owner check for it. F2 (legacy row name kept in the timing-span maps) and F3 (the in-flight-run precondition check is unrecorded) are decisions for the parent. F4 is a test-message NIT.
