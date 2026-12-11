---
round: 2
ledger:
  - key: d6-reflog-read-stops-at-push-entry
    rounds: [1, 2]
    status: resolved
  - key: d7-origin-head-reflog-and-expiry-bound
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: cruft-pack-claim-unpinned-wrong
    rounds: [1, 2]
    status: resolved
  - key: d7-housekeeping-only-on-pair-removal
    rounds: [1, 2]
    status: resolved
  - key: d5-step2-aborts-on-trailing-bolt
    rounds: [1, 2]
    status: resolved
  - key: d3-verification-skips-folded-commits
    rounds: [1, 2]
    status: resolved
  - key: d6-reflog-fact-unpinned-expiry-false
    rounds: [1, 2]
    status: resolved
  - key: d6-no-local-commit-case-goes-to-empty-replay
    rounds: [1, 2]
    status: resolved
  - key: operator-discussion-not-held
    rounds: [1, 2]
    status: resolved
  - key: committer-identity-and-tree-reuse-unpinned
    rounds: [1, 2]
    status: resolved
  - key: baseline-day-coverage-undefined
    rounds: [1, 2]
    status: resolved
  - key: d4-hourly-retry-event-flood
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dobby-test-tier-unnamed
    rounds: [1, 2]
    status: resolved
  - key: origin-not-rid-of-objects-at-once
    rounds: [1, 2]
    status: resolved
  - key: loose-object-figures-narrative
    rounds: [1, 2]
    status: resolved
---

Round 1 raised 15 findings, including one BLOCKING. Round 2 resolved 13 of them. Two remain open at LOW, and each has a fix the review text already gives.

- `d7-origin-head-reflog-and-expiry-bound`: D7 wrongly says `refs/remotes/origin/HEAD` keeps its own reflog. It is a symbolic ref with an empty log.
- `d4-hourly-retry-event-flood`: D8's changed-outcome bound rests on a per-hub stamp. The stamp lives in `dobbyengine.State`, which is per machine.
