---
round: 1
ledger:
  - key: fixer-body-forbids-lym-reply
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: old-scratch-fixer-orphaned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: report-landed-shallow-listing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: kept-location-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gate-report-not-extended
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tally-drops-pending-terminal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: with-a-fixer-counts-rows
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: interrupted-fixer-end-time
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: duplicate-test-assertions
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-reportengine-line
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised ten findings, none carried over, since this is the first round.
Gating: the fixer body's `_lym` ban against the reply path (F1), the orphaned pre-move fixer (F2) and the unpinned kept location (F4).
F5 awaits the parent's ruling on whether `lym gate report` stays unextended.
