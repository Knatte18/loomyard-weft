---
round: 1
ledger:
  - key: card3-tier0-test-spawns-process
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: card7-envkit-nillegal-missing
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: card7-squash-halt-order-reversed
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: card7-index-row-before-protected-refusal
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: keepparentasks-fails-on-dropped-report
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: findlanding-unbounded-ancestry-walk
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: reportcli-doc-misses-landed-verb
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-doc-misses-kept-directory
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shedrun-doc-misses-kept-and-records
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card5-no-tier0-estimate
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised ten findings against a plan of kept-record cards.
The structural ones are the dropped-report failure in card 3's copy step (F5), the unbounded ancestry walk in card 6 (F6),
and the protected-branch landing whose row is written before the parent push resolves (F4, needing the parent's ruling).
The rest are local corrections: a tier0 spawn, envkit seam registration, the order of card 7's squash row, three doc-list omissions and a missing estimate.
