---
round: 2
ledger:
    - key: flow-original-error-lost-after-inverses
      rounds:
        - 1
      status: resolved
    - key: add-rollback-without-recorded-effect
      rounds:
        - 1
      status: resolved
    - key: add-failure-hook-read-past
      rounds:
        - 1
      status: resolved
    - key: ideengine-checks-missing-builder
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: failed-regeneration-subtest-stops-failing
      rounds:
        - 1
      status: resolved
    - key: verb-tests-stop-reading-written-file
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: beam-mark-needs-unpromised-byte-shape
      rounds:
        - 1
      status: resolved
    - key: prime-settings-read-moves-after-lock
      rounds:
        - 1
      status: resolved
    - key: live-state-clone-row-keeps-cli-import
      rounds:
        - 1
      status: resolved
    - key: pair-branch-fields-read-every-name
      rounds:
        - 1
      status: resolved
    - key: add-parent-refuses-on-unread-head
      rounds:
        - 1
      status: resolved
    - key: parallel-test-stubs-package-variable
      rounds:
        - 1
      status: resolved
    - key: worktree-seam-stand-in-duplicated
      rounds:
        - 1
      status: resolved
    - key: checkout-subtests-duplicate-flow-rows
      rounds:
        - 1
      status: resolved
    - key: pair-branch-tier1-tests-not-cut
      rounds:
        - 1
      status: resolved
    - key: add-rule-probe-error-order-merged
      rounds:
        - 1
      status: resolved
    - key: wayforward-prefix-spelling-unstated
      rounds:
        - 1
      status: resolved
    - key: worktree-add-action-comment-turns-false
      rounds:
        - 1
      status: resolved
    - key: clone-reset-check-form-unnamed
      rounds:
        - 1
      status: resolved
    - key: shed-driver-background-names-removed-call
      rounds:
        - 1
      status: resolved
    - key: flow-failed-read-and-stop-have-no-way-out
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: worktree-seam-kit-adds-stand-in
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: workspace-builder-test-stand-ins
      rounds:
        - 2
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised its findings on failure paths of the moved flows, the workspace builder seam's tests,
the order of fact reads and test economy.
Round 2 closes most of them.

Still open or newly opened:

- Failure paths: the rules now keep action errors, but failed reads and stops have no way out of add and clone.
- Workspace builder seam tests: ideengine checks are again missed by a hand-written list,
  and the anchor-change subtest no longer checks what the verb wrote.
- Test stand-ins: the fixes for the seam and for the shared worktree fake run into `PATTERN-test-stand-ins`.
  The builder case also conflicts with the approved decisions and needs a parent ruling or moved tests.
