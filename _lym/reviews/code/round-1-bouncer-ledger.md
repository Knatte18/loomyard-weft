---
round: 1
ledger:
  - key: orch-week-rate-numbered-orch-kind
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-merge-danger-door-two-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: orch-week-rate-wall-time-start-diluted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: forecast-counts-orchs-of-every-hub
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: show-accounts-orch-rate-rounding
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1: five findings. The gating one is F1, where orchWeekRate matches the orch kind exactly and so misses numbered orch strands. F2 asks for the summary's door to read one-way. F3 concerns the wall-time start diluting a just-started orch's rate. F4 is the hub-wide count, left to the parent. F5 is the two-decimal rendering of the shown rate.
