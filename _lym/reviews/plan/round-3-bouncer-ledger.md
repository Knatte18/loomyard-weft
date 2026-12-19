---
round: 3
ledger:
  - key: no-line-budget-for-d1-goal
    rounds: [1]
    status: resolved
  - key: card8-moved-posix-steps-lack-windows-skip
    rounds: [1]
    status: resolved
  - key: card1-rig-leaves-helpers-outside
    rounds: [1]
    status: resolved
  - key: cost-report-keeps-two-compute-tests
    rounds: [1]
    status: resolved
  - key: convergence-report-keeps-many-compute-tests
    rounds: [1]
    status: resolved
  - key: card11-keeps-wording-pin-d5-names
    rounds: [1]
    status: resolved
  - key: test-count-figures-miss-run-calls
    rounds: [1]
    status: resolved
  - key: cards-11-14-missing-after
    rounds: [1]
    status: resolved
  - key: card2-computed-path-empty-share-unstated
    rounds: [1]
    status: resolved
  - key: card5-boundary-field-cannot-carry-replace
    rounds: [1]
    status: resolved
  - key: card10-leaves-farmlink-file-with-one-helper
    rounds: [1]
    status: resolved
  - key: card7-kept-cross-package-case-emptied
    rounds: [2]
    status: resolved
---
Round 1: eleven findings, none BLOCKING, all resolved by round 2.
Round 2: one BLOCKING finding on card 7's kept cross-package case.
Round 3: no findings; the card 7 finding is resolved. Converged.

Noted by the round 3 review outside its findings, for the parent, with no ledger key: card 8's `Uses` refs are `glyph-ambiguous` on the half-done tree of batch 01, card 1 also fails the plan gate on that tree, and card 10 removes the only check that a local-rerun shortage reaches `runEnd.shortage`.
