---
round: 1
ledger:
  - key: carry-lost-when-account-letters-fail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: d10-per-worktree-drift-carry-not-built
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: board-intake-row-ignores-cell-overrides
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: autonomy-cells-reader-drops-unread-chain
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cell-fold-writes-refused-verdict
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: notice-names-no-user-note
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: template-example-sets-default
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: stencil-and-overview-tie-agents-to-full
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: stallchain-test-name-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round. The gating finding is the lost judge_ask_parent entry carry when the account letter list does not read. The D10 per-worktree drift carry gap needs the parent's ruling. The rest are LOW or NIT local corrections.
