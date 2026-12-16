---
round: 2
ledger:
  - key: empty-prefix-hides-foreign-run
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: missing-origin-ledger-reads-as-empty
    rounds: [1]
    status: resolved
  - key: run-here-branch-silently-omitted
    rounds: [1]
    status: resolved
  - key: review-author-branch-swept-on-origin
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: archive-tag-reported-before-made
    rounds: [1]
    status: resolved
  - key: summary-promises-moved-branch-reason
    rounds: [1]
    status: resolved
  - key: fail-closed-board-read-untested
    rounds: [1]
    status: resolved
  - key: claim-after-listing-not-seen
    rounds: [1]
    status: resolved
  - key: parent-chain-from-local-board
    rounds: [1]
    status: resolved
  - key: remote-flag-help-stale
    rounds: [1]
    status: resolved
  - key: kept-reason-comment-misses-origin-only
    rounds: [1]
    status: resolved
---
Round 1 found eleven faults in the origin-only branch sweep. Round 2 resolved nine of them. Two remain.

The first is the review-author branch. The arbiter ruled that an origin-only branch whose slug has a local set-aside tag on a marked commit must be kept. Nothing in the diff builds that rule, so it stays open at MEDIUM design.

The second is the slug collision under a prefix with no slash. `runNeed` still yields a standing run's branch when another entry's slug matches the name. It is reopened at LOW from the round 1 empty-prefix key, since the earlier fix narrowed the suffix rule too far.
