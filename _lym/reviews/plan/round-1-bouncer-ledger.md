---
round: 1
ledger:
    - key: reedengine-tier0-set-not-reached
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: second-report-run-cannot-show-lost-holder
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: kept-test-comments-cite-deleted-files
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: validator-rows-pin-error-wording
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: deleted-tier2-files-not-accounted-per-test
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: card6-build-constraints-and-helper-moves
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: card16-orphan-step-order
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: title-prime-name-is-identity
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: window-target-subtest-add-outcome
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: one-rig-file-criterion-unrecorded
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
---
Round 1, first ledger. Ten findings.

The weight is in test accounting. The plan does not fold or delete the reedengine tier0 `fakeTmux` tests that the report does not list, so the acceptance criterion on the admitted set cannot hold. The tier2 cards give scenario lists instead of per-test destinations, which already lost `TestListSessions_RealTmux`.

The other gating points are the second report run as proof, stale file citations in kept test comments, and validator rows that pin error wording.

The one-rig-file item waits on a ruling by the parent.
