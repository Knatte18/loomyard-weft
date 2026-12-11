---
round: 1
ledger:
    - key: tentreach-test-windows-skip
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: socket-probe-bind-error-passes-as-no-reach
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: probe-failure-reported-as-shell-exit
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: shuttleengine-doc-missing-new-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: identity-records-deleted-before-save
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings, and all are open.

- F1 is the one gating finding. TestTentReach skips on Windows inside its body, and the fix is a `!windows` build constraint.
- F2 and F5 are LOW design findings. F2 is the socket probe's handling of bind errors, which changes an error contract. F5 is the order of identity record deletion against the save.
- F3, F4 and F6 are LOW consistency findings. They cover the probe's error message, the package doc and the blast radius line.
