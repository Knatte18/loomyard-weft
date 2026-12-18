---
round: 1
ledger:
  - key: stale-gate-retired-mark-survives-requires-fans-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding. F1 (LOW, design) says the gate-retired mark is not cleared when the requires-fans refusal archives the round at `internal/shedadapters/burlerfix.go:373`, so a resume hands the round on instead of refusing it. The fix is local: clear the mark in that branch before `archiveRound()`. It is below the gating threshold, so the loop converges.
