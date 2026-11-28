---
round: 1
ledger:
  - key: owed-tag-read-failure-reads-as-nothing-owed
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: child-non-transport-read-error-unmapped
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: remove-archive-tag-on-pre-commit-tip
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: result-fields-have-no-channel
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: remote-outcome-tag-fields-deleted-before-callers-move
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: child-ancestry-reads-add-git-processes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: core-wording-needs-engine-only-names
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: task-branch-delete-non-refusal-failure-fails-remove
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pair-reads-reshape-misses-outside-callers
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: detached-push-skip-untried-lock-reads-as-held
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: remove-deleted-tests-named-holders-do-not-hold
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: origin-read-refusal-has-no-kind
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: primary-weft-branch-gate-callers-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: owner-archive-deleted-test-missing-from-delete-list
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-comments-name-moved-archive-symbols
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: refill-check-listed-as-list-ending-runner
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: records-root-branch-unreachable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: weft-leftover-partial-facts-have-no-shape
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: moved-origin-lease-rows-credited-to-core-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

First round, so every key is new and open.

The weight is in how the teardown rules on the core's types carry what today's code does:
read failures and their error texts, result fields, boundaries between a mutation and the read that follows it, and the order and number of reads.
The rest is caller coverage for reshaped or deleted symbols, test holders for deleted tests, and stale lists and comments.
