---
round: 1
ledger:
  - key: server-kill-row-lists-before-server-gone
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: episode-set-path-has-no-regression-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: shell-only-panes-listed-before-shell-foreground
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gone-window-readback-row-timing-dependent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shell-window-move-order-no-longer-pinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: redundant-absent-session-subtest
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: narrow-no-session-open-window-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-file-headers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: change-description-unbacked-claims
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first review; no earlier ledger exists.
Two design findings at MEDIUM gate the round.
F1 is a race on a killed server in a moved list-panes test.
F2 is a missing regression guard for the set path of the shell-check-failed option.
Seven LOW findings cover test timing, loosened order assertions, test economy, stale headers and unbacked change-description claims.
