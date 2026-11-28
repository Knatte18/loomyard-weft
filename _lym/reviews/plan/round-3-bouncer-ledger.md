---
round: 3
ledger:
  - key: owed-tag-read-failure-reads-as-nothing-owed
    rounds: [1]
    status: resolved
  - key: child-non-transport-read-error-unmapped
    rounds: [1]
    status: resolved
  - key: remove-archive-tag-on-pre-commit-tip
    rounds: [1]
    status: resolved
  - key: result-fields-have-no-channel
    rounds: [1]
    status: resolved
  - key: remote-outcome-tag-fields-deleted-before-callers-move
    rounds: [1]
    status: resolved
  - key: child-ancestry-reads-add-git-processes
    rounds: [1]
    status: resolved
  - key: core-wording-needs-engine-only-names
    rounds: [1]
    status: resolved
  - key: task-branch-delete-non-refusal-failure-fails-remove
    rounds: [1]
    status: resolved
  - key: pair-reads-reshape-misses-outside-callers
    rounds: [1]
    status: resolved
  - key: detached-push-skip-untried-lock-reads-as-held
    rounds: [1]
    status: resolved
  - key: remove-deleted-tests-named-holders-do-not-hold
    rounds: [1]
    status: resolved
  - key: origin-read-refusal-has-no-kind
    rounds: [1]
    status: resolved
  - key: primary-weft-branch-gate-callers-unstated
    rounds: [1]
    status: resolved
  - key: owner-archive-deleted-test-missing-from-delete-list
    rounds: [1]
    status: resolved
  - key: stale-comments-name-moved-archive-symbols
    rounds: [1]
    status: resolved
  - key: refill-check-listed-as-list-ending-runner
    rounds: [1]
    status: resolved
  - key: records-root-branch-unreachable
    rounds: [1]
    status: resolved
  - key: weft-leftover-partial-facts-have-no-shape
    rounds: [1]
    status: resolved
  - key: moved-origin-lease-rows-credited-to-core-tests
    rounds: [1, 2]
    status: resolved
  - key: owed-push-helper-non-transport-read-unmapped
    rounds: [2]
    status: resolved
  - key: task-tip-read-failure-reads-as-failed-archive
    rounds: [2]
    status: resolved
  - key: sweep-owed-pushes-two-incompatible-owners
    rounds: [2]
    status: resolved
  - key: remove-no-reread-after-worktree-removals
    rounds: [2]
    status: resolved
  - key: owed-push-helper-tested-past-its-surface
    rounds: [2]
    status: resolved
  - key: remove-local-steps-run-after-child-hand-off
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: no-records-origin-drops-task-branch-delete
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 1 raised its keys in how the teardown rules on the core's types carry today's behavior,
and in caller coverage, test holders and stale text.
Round 2 reported them resolved except one wrong holder of the moved-origin lease rows,
and raised new keys around card 02's owed-push helper and task-tip read, and card 03's missing reread.

Round 3 reports every earlier key resolved.
Its two keys are new, and both are places where the rule's action list departs from today's behavior:
card 03 orders the removal's local steps after the teardown-child hand-off,
and card 02's no-origin skip also drops the task-branch delete.
