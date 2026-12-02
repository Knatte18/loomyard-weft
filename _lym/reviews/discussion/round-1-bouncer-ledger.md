---
round: 1
ledger:
  - key: d4-skip-rests-on-verify-not-callers
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: mixed-result-rerun-clears-budget-finding
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d5-finalize-call-not-always-whole
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d3-touched-set-equated-with-diff-scope
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: budget-rerun-test-failure-verdict-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: rerun-measurements-double-count-in-report
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: budget-rerun-meets-existing-reruns
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: slot-constraint-vs-rerun-routing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d2-never-cached-claim-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d6-window-assumes-every-machine-rebuilt
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tier1-criterion-exempt-margin-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: older-lym-fact-stated-twice
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round; no earlier ledger exists.
The record's config placement (D1) held up.
The defects cluster in D4, where a budget-only verdict must halt at every caller that reruns, bisects or hands to a fixer, and in D3 and D5, whose touched set and whole-tree premises are wider than the record states.
F1, F2, F3 and F5 change the design and need a fresh review in round 2; the remaining entries are local corrections.
