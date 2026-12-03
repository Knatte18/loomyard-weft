---
round: 1
ledger:
  - key: extension-leaves-strandless-marker-deadline
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: notice-hold-blind-before-start-returns
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: package-doc-overstates-marker-removal
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, with no prior ledger.
`extension-leaves-strandless-marker-deadline` (F1): a usage-limit extension moves the attempt record's deadline
but not that of a strandless marker of the same attempt.
`notice-hold-blind-before-start-returns` (F2): the batten notice hold misses an arbiter whose start has not returned;
the review calls it no regression and outside the board entry, and leaves widening to the run's parent.
`package-doc-overstates-marker-removal` (F3): the `shedarbiter` package doc misstates when the marker is removed.
