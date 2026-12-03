---
round: 1
ledger:
  - key: corpus-events-hand-written-feed-gatefixer-rows
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: failed-hold-row-no-longer-distinguishes-held
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: running-row-passes-without-the-hold
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: case-source-keeps-home-path
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised four findings.
F1 maps to the reconstructed events and needs the parent's call.
F2 and F3 are gatefixer rows that pass whether or not the hold works.
F4 is the encoded home path left in the case's source line.
