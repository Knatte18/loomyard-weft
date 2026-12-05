---
round: 1
ledger:
  - key: session-never-fits-empty-window
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: first-launch-unjudged-by-expected-time
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: undecodable-session-history-not-repaired
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reference-doc-seven-day-refuses-none
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: package-doc-seven-day-refuses-none
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lymdirs-doc-usagedirname-placement
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: duplicate-fit-refusal-test-row
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

First round.
F1 (BLOCKING) is a launch that waits forever when its own rate over its expected time exceeds the bound.
F2 is the first launch of a run skipping the fit check.
F3 is an undecodable session history never repaired.
F4 to F6 are doc statements that contradict or omit the new behaviour, and F7 is a redundant test row.
