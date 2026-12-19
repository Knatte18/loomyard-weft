---
round: 2
ledger:
    - key: card6-attach-steps-unreachable
      rounds:
        - 1
      status: resolved
    - key: aggregate-goal-no-card-line-budget
      rounds:
        - 1
      status: resolved
    - key: card11-batchingnudge-rows-unplaced
      rounds:
        - 1
      status: resolved
    - key: redundancy-run-command-departs
      rounds:
        - 1
      status: resolved
    - key: card14-misses-shuttle-reed-inventory-row
      rounds:
        - 1
      status: resolved
    - key: redundancy-report-cannot-prove-deletion
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 opened five findings (card 6's attach steps, the cut cards' missing line budgets, card 11's unplaced `TestBatchingNudge` rows, the redundancy run command, card 14's missed inventory row).
Round 2 reports all five resolved.

Round 2 opened one finding: cards 9, 14, 20 and the overview's Deletion by report bullet treat the post-cut redundancy report as proof that no deleted test held a rule alone, but the report cannot show lost coverage.
The fix changes the deletion rule, so it needs a fresh review.

Round 2 also listed defects outside its incremental reach (cards 1, 5, 6, 8, 10, 11, 13, 15, 16, 19). They are not findings and hold no ledger key.
