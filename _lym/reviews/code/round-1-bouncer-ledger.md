---
round: 1
ledger:
  - key: empty-lease-deletion-refusals-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: loosened-check-trailers-lack-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: round-lock-held-after-failed-subtest
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: remote-refs-lock-held-after-failure
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: early-push-failure-reported-as-blocked
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-git-call-figure-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-removed-checks-list-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: test-doc-comments-reversed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round: 8 findings, none gating.

- Test coverage: one D8 row is missing (empty lease on branch and tag deletion, and no invalid-lease case for `DeleteRemoteTagsLeased`).
- Test failure handling: three LOW findings on locks left held and a push error that is not shown.
- Change description and comments: a git-call figure one short, an incomplete list of removed checks, and doc comments on the wrong functions.
- Loosened checks: the review leaves the removals in place and defers the trailers' wording to the run's parent.
