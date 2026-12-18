---
round: 2
ledger:
  - key: carry-lost-when-account-letters-fail
    rounds: [1]
    status: resolved
  - key: d10-per-worktree-drift-carry-not-built
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: board-intake-row-ignores-cell-overrides
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: autonomy-cells-reader-drops-unread-chain
    rounds: [1]
    status: resolved
  - key: cell-fold-writes-refused-verdict
    rounds: [1]
    status: resolved
  - key: notice-names-no-user-note
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: template-example-sets-default
    rounds: [1]
    status: resolved
  - key: stencil-and-overview-tie-agents-to-full
    rounds: [1]
    status: resolved
  - key: stallchain-test-name-stale
    rounds: [1]
    status: resolved
---

Round 1 raised nine findings. Round 2 resolved six: the lost carry when account letters fail, the cells reader dropping an unread chain, the cell fold writing a refused verdict, the template example, the stencil and overview wording, and the stale test name. Three stay open. The per-worktree drift carry and the missing user note in the notice are decision-class and held by the parent under the arbiter's rulings. The board Intake row disagrees with the dobby when the cell reading fails but the level reads. That finding is design-class but LOW, so it does not block.
