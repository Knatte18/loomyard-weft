---
round: 1
ledger:
  - key: settle-existing-stops-attempt-guid-not-marker-guid
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: attach-not-found-exits-conclude-without-stop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spawn-path-test-exact-stop-count-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three LOW findings, none gating.
F1 (`settleExisting` stops the attempt record's guid rather than the marker's) and F2 (attach not-found exits conclude without a stop) are narrow-window gaps in ending the tackler's strand.
F3 (exact stop count dropped from `TestTacklerCall_SpawnPath`, with no `Loosened-Check:` trailer) is a test-strength gap.
Each fix is local and its text states the result.
