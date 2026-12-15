---
round: 1
ledger:
  - key: merge-parent-task-charged-merge-growth
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: mergedbytes-subtracts-dropped-excess
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card-headroom-spec-lacks-new-measure
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: repo-test-repeats-unit-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: verifygate-comment-says-head
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings (F1 to F5), none gating. F1 is a decision on whether to accept or build the beam merge-parent case. F2 is a LOW design gap in `mergedBytes`. F3 to F5 are consistency items in a spec bullet, a redundant test row and a doc comment.
