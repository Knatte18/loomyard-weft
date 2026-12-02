---
round: 1
ledger:
  - key: empty-old-area-refused-on-read
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: loosened-rows-no-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: movebetween-scalar-area-mismatch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: prose-names-retired-tapestry-config
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: retired-modules-rebuilt-per-key
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings, none seen before.
F1 (`empty-old-area-refused-on-read`) gates: a read refuses an empty old area or an empty retired object, against D4 and D5.
F2 asks for a `Loosened-Check:` trailer on two loosened rows.
F3 covers `MoveBetween` on a scalar versus an area; its fix may turn into a decision.
F4 is leftover prose naming the tapestry config, and F5 is a per-key `RetiredModules()` rebuild.
