---
round: 1
ledger:
  - key: beammodes-steps-write-sources-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-base-pair-add-count
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lock-dir-step-stale-failure-message
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three consistency findings, none gating.

- `beammodes-steps-write-sources-claim` (F1): the `TestBeamModes` doc comment and the change description say each step writes every source it asserts on, but later steps keep files step 1 set.
- `summary-base-pair-add-count` (F2): the change description says 29 base pair adds where the review counts 26.
- `lock-dir-step-stale-failure-message` (F3): a `Fatalf` message in the lock-directory step still says "freshly added pair".
