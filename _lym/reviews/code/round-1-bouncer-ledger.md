---
round: 1
ledger:
  - key: farm-bare-mode-word-panics
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lym-files-doc-lacks-farm-window-script
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: window-promises-start-before-setup
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-missing-status-directory
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-describe-runs-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings and none is BLOCKING.
The review says the change does what the entry asks: one window opens at logon, holds WSL through a shell loop, and states the farm's state.

- Gating: the bare `lym farm` panic in `cmd/lym/farm.go`, and the door line of the change description.
- Not gating: the peers directory list in the rule document, the window's promise of a start before setup has run, the doc sentence on a missing status directory, and three comments that describe runs alone.

Each finding states its own correction, so all are marked mechanical.
Nothing of the Windows script was run in the review, since the reviewing machine has no Windows.
