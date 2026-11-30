---
round: 1
ledger:
  - key: flow-original-error-lost-after-inverses
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: add-rollback-without-recorded-effect
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: add-failure-hook-read-past
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: ideengine-checks-missing-builder
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: failed-regeneration-subtest-stops-failing
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: verb-tests-stop-reading-written-file
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: beam-mark-needs-unpromised-byte-shape
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: prime-settings-read-moves-after-lock
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: live-state-clone-row-keeps-cli-import
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: pair-branch-fields-read-every-name
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: add-parent-refuses-on-unread-head
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: parallel-test-stubs-package-variable
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: worktree-seam-stand-in-duplicated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: checkout-subtests-duplicate-flow-rows
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: pair-branch-tier1-tests-not-cut
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: add-rule-probe-error-order-merged
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: wayforward-prefix-spelling-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: worktree-add-action-comment-turns-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: clone-reset-check-form-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shed-driver-background-names-removed-call
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, and every finding is new and open.

The findings group into these concerns:

- Flows moved into rules with action lists change behavior on failure paths: the original error, the rollback trigger, the test hook and the probe error order.
- The workspace builder seam leaves tests, a byte-shape contract and the order of the prime settings read unsettled.
- Rule fields and refusals read facts in a different order or number than today's code.
- Test economy: duplicated support and tests kept beside the new flow tables.
