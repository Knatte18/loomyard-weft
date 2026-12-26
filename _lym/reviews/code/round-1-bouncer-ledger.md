---
round: 1
ledger:
  - key: overview-dobby-stale-autonomy-level-full
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: loom-plan-spec-verify-fixer-omits-budget-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-hubreconcile-editor-save-no-config-walk
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all on prose.

- The dobby engine row of the package tree in `docs/overview.md` still uses the old autonomy level name `full`.
- The verify fixer's exception in `contracts/specs/loom-plan-spec.md` leaves out a failure on budget findings alone.
- The hub reconcile row in `docs/overview.md` counts any `lym config` write, though only `--set` and `--unset` start the walk.

None is design-class or BLOCKING, so the loop converged in this round. The review rejected one further point as older than the diff and outside the goal.
