---
round: 1
ledger:
  - key: card6-attach-steps-unreachable
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: aggregate-goal-no-card-line-budget
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card11-batchingnudge-rows-unplaced
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: redundancy-run-command-departs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card14-misses-shuttle-reed-inventory-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened five findings.

- Card 6 (`06-root-gated-flow.md`): the attach steps cannot reach the finished-run and dead-strand branches they name, so the flow needs differently seeded state.
- Overview Aggregate goal (D1): cut cards 9, 14 and 20 carry no line budget. This is the only gating finding.
- Card 11 (`11-claude-slice-rule.md`): three `TestBatchingNudge` rows are neither kept, moved nor dropped.
- Cards 9, 14, 20: the redundancy runs differ from the parent's latest recorded command and name no stderr evidence line.
- Card 14: the D8 inventory update misses `shuttle-reed.md:97`, which cites a file card 13 deletes.
