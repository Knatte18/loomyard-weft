---
round: 1
ledger:
  - key: bounded-refusal-departs-from-goal
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: held-lock-sync-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: worst-case-wait-stacking
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: stale-doc-ownerPushRetryWait
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-doc-PassExitBoardPushDeferred
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-omits-ahead-of-write
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1, the first ledger. Seven findings (F1 to F7), mapped in order to the keys above. None is BLOCKING and the only design finding is LOW, so the loop converges. F1 and F3 are decisions left to the parent. The rest are local fixes.
