---
round: 1
ledger:
  - key: lifecycle-and-droplocal-test-cut-uncarried
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: card1-trailer-tag-validation-tests-deleted
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card4-weft-lock-failure-rollback-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card4-anchor-refusal-rows-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card3-droplocal-reset-row-dropped
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card5-originnamespaceat-branches-unreached
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card1-card6-trailercommits-conflict
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: testonlycode-chain-closeout-uncarried
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: card11-tier1-measurement-scope
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card2-failed-warp-commit-return
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card4-no-upstream-integration-refusal-placement
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: card5-refnames-test-file-left-empty
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card7-boardkit-test-file-location
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card2-recordsgit-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card1-trailer-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card8-both-anchors-comment-missed
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: card2-commitweftpaths-header-stale
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round: every key is new and open.

The gating items are the uncarried test cut (BLOCKING), the rollback lost on a failed weft write lock,
and the tier1 measurement command.
A recurring theme beside them: cards that move rules into the core drop engine tests
that alone reach a branch or argument still in the engine (cards 1, 3, 4 and 5).
