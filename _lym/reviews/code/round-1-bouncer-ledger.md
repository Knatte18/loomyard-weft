---
round: 1
ledger:
  - key: grant-beats-move-keeps-farm-weighing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: choice-record-lacks-deciding-inputs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: placement-trace-and-record-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: farm-rerun-record-says-farm
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-down-mid-wait-erases-weighing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unread-local-pool-zero-weighing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: choose-machine-assertion-tautological
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: local-pick-test-wall-clock
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: barred-auto-test-row-redundant
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unrelated-tier-timeout-change
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 opened every key.
The main cluster is the placement record: whether it and the printed line give the reason that placed the run on each path, whether it holds the inputs that decide a pick, and whether tests pin it.
The rest concerns test quality and one tier-timeout change that the amended entry does not ask for.
