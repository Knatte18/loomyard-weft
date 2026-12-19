---
round: 2
ledger:
    - key: reedengine-tier0-set-not-reached
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: parallel-subtest-swaps-package-state
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: second-report-run-cannot-show-lost-holder
      rounds:
        - 1
      status: resolved
    - key: kept-test-comments-cite-deleted-files
      rounds:
        - 1
      status: resolved
    - key: validator-rows-pin-error-wording
      rounds:
        - 1
      status: resolved
    - key: deleted-tier2-files-not-accounted-per-test
      rounds:
        - 1
      status: resolved
    - key: card6-build-constraints-and-helper-moves
      rounds:
        - 1
      status: resolved
    - key: card16-orphan-step-order
      rounds:
        - 1
      status: resolved
    - key: title-prime-name-is-identity
      rounds:
        - 1
      status: resolved
    - key: window-target-subtest-add-outcome
      rounds:
        - 1
      status: resolved
    - key: one-rig-file-criterion-unrecorded
      rounds:
        - 1
      status: resolved
---
Round 1 raised ten findings, weighted toward test accounting. Round 2 reports nine of them resolved, the one-rig-file item by a parent entry dated 2026-12-19.

Still open is the reedengine tier0 admitted set. The fake-driven tests are now folded or deleted, but tests that drive no fake (config and state tests among them) still stay. It dropped from BLOCKING to MEDIUM in the review.

New in round 2: the per-test destination list added to card 10 puts a test that swaps the tmux version probe among parallel subtests, against D5.
