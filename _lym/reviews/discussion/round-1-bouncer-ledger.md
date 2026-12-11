---
round: 1
ledger:
  - key: d6-reflog-read-stops-at-push-entry
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d7-origin-head-reflog-and-expiry-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cruft-pack-claim-unpinned-wrong
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: d7-housekeeping-only-on-pair-removal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d5-step2-aborts-on-trailing-bolt
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d3-verification-skips-folded-commits
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-reflog-fact-unpinned-expiry-false
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-no-local-commit-case-goes-to-empty-replay
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: operator-discussion-not-held
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: committer-identity-and-tree-reuse-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: baseline-day-coverage-undefined
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d4-hourly-retry-event-flood
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: dobby-test-tier-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: origin-not-rid-of-objects-at-once
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: loose-object-figures-narrative
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised 15 findings: 1 BLOCKING, 8 MEDIUM, 5 LOW and 1 NIT. The core defect is F1. D6's last-held-tip read stops at the push entry that D5 step 4 writes, so the squashing machine cannot realign. The other design findings concern the reflog and gc bounds (F2, F3, F4, F7), D5's abort on a trailing Bolt (F5) and D3's thin verification (F6). F9 awaits the run's parent.
