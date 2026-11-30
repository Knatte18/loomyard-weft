---
round: 3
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
    - key: failed-regeneration-subtest-stops-failing
      rounds:
        - 1
      status: resolved
    - key: verb-tests-stop-reading-written-file
      rounds:
        - 1
        - 2
      status: resolved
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
    - key: worktree-seam-kit-adds-stand-in
      rounds:
        - 2
      status: resolved
    - key: workspace-builder-test-stand-ins
      rounds:
        - 2
      status: resolved
    - key: clone-ignored-files-row-fails-without-builder
      rounds:
        - 3
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: cards-leave-facts-to-find-while-running
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised its findings on failure paths of the moved flows, the workspace builder seam's tests,
the order of fact reads and test economy.
Round 2 raised failure paths of add and clone, the seam's tests and test stand-ins.
Round 3 closes all of those, the stand-in question through a parent decision that puts workspace file assertions
in ideengine tests.

Open after round 3:

- A fabric clone test expects file names that only an installed builder produces.
- Cards 2 and 3 leave test and failure-path facts to the implementer,
  and card 3's fallback would drop assertions the decision record keeps.

The round-3 review also lists defects it saw and did not raise, because an incremental round takes a new finding
only at BLOCKING on changed text.
They carry no key here.
