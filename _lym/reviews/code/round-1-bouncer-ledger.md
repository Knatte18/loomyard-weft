---
round: 1
ledger:
  - key: local-run-prelisting-warning-missing-from-result-log
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding, F1: when the untracked-file listing taken before a local tier run fails, the warning goes to stderr and the lym log but not to the run's result log. The review's fix text already fixes the correction, so it is mechanical. It is LOW, so it does not gate.
