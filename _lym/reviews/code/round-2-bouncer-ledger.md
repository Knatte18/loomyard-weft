---
round: 2
ledger:
  - key: orch-week-rate-numbered-orch-kind
    rounds: [1, 2]
    status: resolved
  - key: summary-merge-danger-door-two-way
    rounds: [1, 2]
    status: resolved
  - key: orch-week-rate-wall-time-start-diluted
    rounds: [1, 2]
    status: resolved
  - key: forecast-counts-orchs-of-every-hub
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: show-accounts-orch-rate-rounding
    rounds: [1, 2]
    status: resolved
---

Round 1 raised five findings. Round 2 resolved four of them: the numbered-orch matcher, the one-way merge door, the wall-time start and the rate rounding. The fifth, the machine-wide orch count, is held as a LOW decision for the parent. The parent and arbiter ruled to accept it, because the limit is max(orchReserve, 100 - need).
