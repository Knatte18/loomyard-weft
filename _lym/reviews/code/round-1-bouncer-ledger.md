---
round: 1
ledger:
  - key: raddle-report-reused-slug-mixes-stores
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cleanup-board-segment-hides-raddle-stores
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: prune-store-removal-failure-half-applies
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: raddle-store-removal-trigger-wider-than-goal
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: boardcli-doc-store-removal-rule
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 was the first review of the raddle-store-prune diff.
It found that both goal changes are in place: `Board.Prune` removes spent raddle stores, and `lym report raddle` reads removed stores from the board branch's history.

Open after round 1:

- **raddle-report-reused-slug-mixes-stores** (F1, design MEDIUM, gating): once the slug guard leaves with a store, a part slug can be reused. `raddleRow` then sums every archive tag for that slug, so per-store cost and the unlanded list mix runs. The fix bounds each store's tags by time window, which changes how the report attributes runs, so it needs a fresh review.
- **cleanup-board-segment-hides-raddle-stores** (F2, consistency MEDIUM): the `lym cleanup` board segment deletes stores but reports only `removed`, and its help line is stale.
- **prune-store-removal-failure-half-applies** (F3, design LOW): a `RemoveAll` error in afterSave skips the decision records, the render and the sync. The fix is to log the error and continue.
- **raddle-store-removal-trigger-wider-than-goal** (F4, decision LOW): `offBoard` removes a store once no slug it names is on the board, which is wider than the goal's "done and pruned". The parent has to choose.
- **boardcli-doc-store-removal-rule** (F5, consistency LOW): the boardcli doc leaves out the Sketch's own entry from the removal rule.
