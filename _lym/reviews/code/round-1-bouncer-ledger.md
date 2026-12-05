---
round: 1
ledger:
  - key: arbiter-stencil-contradictory-open-choice-rule
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: no-test-handback-stays-with-parent-without-takeshandback
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-calls-moved-arbiter-code-unchanged
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings (F1 to F4), one gating.
F1: the arbiter stencil's general hand-on rule contradicts the tackler hand-back section.
F2: no test pins that a seam without `TakesHandBack` keeps a hand-back with the parent at full autonomy.
F3: the change description's blast radius is too narrow.
F4: the change description calls the moved arbiter code unchanged.
