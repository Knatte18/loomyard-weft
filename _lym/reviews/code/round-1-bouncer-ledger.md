---
round: 1
ledger:
  - key: adopt-pair-loop-refusal-way-forward
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: new-worktree-keeps-stale-account-row
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: adopt-account-refusal-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: teardown-account-row-drop-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: listing-account-decision-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dobby-tick-board-read-per-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: readme-account-column-shape
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: unread-chain-leaves-account-zero
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: absent-beam-error-refused-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: takeover-local-pair-not-reresolved
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: account-doc-names-retired-pin-key
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: stale-parent-chain-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: plain-project-run-settings-test-not-tier0
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-setting-absent-beam-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-background-summary-drift
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every entry is new and open.
The weight sits on the per-worktree account row: its lifecycle at worktree creation, adopt, takeover and teardown, and the tests for it.
The rest concerns board reads on the dobby tick, how the README and listing show accounts, and wording.
