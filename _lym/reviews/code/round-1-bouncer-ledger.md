---
round: 1
ledger:
  - key: resume-mid-clear-cycle-skips-role
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: role-change-report-consumed-by-unread-renders
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-misattributes-appended-system-prompt
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: restart-row-asserts-static-stencil-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: narrow-render-role-file-report-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: redundant-unchanged-role-pointer-assertion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings.
F1 (`resume-mid-clear-cycle-skips-role`) and F2 (`role-change-report-consumed-by-unread-renders`) are gating design findings.
F3 to F6 are LOW consistency findings: a change-description misattribution and three test-economy items.
Nothing recurs, since this is the first round.
