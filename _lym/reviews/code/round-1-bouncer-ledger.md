---
round: 1
ledger:
  - key: exit-relaunch-owner-check-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dropped-exit-relaunch-logged-as-relaunch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: exit-relaunch-rows-assert-static-stencil-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings.
F1 maps to `exit-relaunch-owner-check-untested`, F2 to `dropped-exit-relaunch-logged-as-relaunch`, F3 to `exit-relaunch-rows-assert-static-stencil-prose`.
All three fixes are local corrections whose result the finding text already fixes.
