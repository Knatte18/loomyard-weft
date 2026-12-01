---
round: 2
ledger:
    - key: lifecycle-and-droplocal-test-cut-uncarried
      rounds:
        - 1
      status: resolved
    - key: card1-trailer-tag-validation-tests-deleted
      rounds:
        - 1
      status: resolved
    - key: card4-weft-lock-failure-rollback-lost
      rounds:
        - 1
      status: resolved
    - key: card4-anchor-refusal-rows-dropped
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: card3-droplocal-reset-row-dropped
      rounds:
        - 1
      status: resolved
    - key: card5-originnamespaceat-branches-unreached
      rounds:
        - 1
      status: resolved
    - key: card1-card6-trailercommits-conflict
      rounds:
        - 1
      status: resolved
    - key: testonlycode-chain-closeout-uncarried
      rounds:
        - 1
      status: resolved
    - key: card11-tier1-measurement-scope
      rounds:
        - 1
      status: resolved
    - key: card2-failed-warp-commit-return
      rounds:
        - 1
      status: resolved
    - key: card4-no-upstream-integration-refusal-placement
      rounds:
        - 1
      status: resolved
    - key: card5-refnames-test-file-left-empty
      rounds:
        - 1
      status: resolved
    - key: card7-boardkit-test-file-location
      rounds:
        - 1
      status: resolved
    - key: card2-recordsgit-header-stale
      rounds:
        - 1
      status: resolved
    - key: card1-trailer-header-stale
      rounds:
        - 1
      status: resolved
    - key: card8-both-anchors-comment-missed
      rounds:
        - 1
      status: resolved
    - key: card2-commitweftpaths-header-stale
      rounds:
        - 1
      status: resolved
    - key: card11-remeasure-green-carry
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised the keys that start in round 1.
Round 2 closed them all but the anchor-change refusal rows of card 4:
the rows are now named, but several assert nothing that fails when their branch is removed.

Round 2 added one key on card 11:
its measuring command can be carried by the gate's green record, so a repeated run runs no test.

The recurring theme is cards that move rules into the core and weaken or drop the engine tests
that alone reach a branch still in the engine.

The round 2 review also lists defects it saw and did not file under its incremental rule;
they are not ledger entries.
