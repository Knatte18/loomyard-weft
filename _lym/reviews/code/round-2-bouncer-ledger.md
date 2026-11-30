---
round: 2
ledger:
    - key: red-batch-gate-lost-on-digest-replacement
      rounds:
        - 1
      status: resolved
    - key: run-end-batch-gate-section-untested
      rounds:
        - 1
      status: resolved
    - key: missing-root-cause-trailer
      rounds:
        - 1
      status: resolved
    - key: blast-radius-omits-weaver
      rounds:
        - 1
      status: resolved
    - key: stuck-batch-listed-in-gate-summary-section
      rounds:
        - 1
      status: resolved
    - key: needs-parent-batch-gate-carry-unpinned
      rounds:
        - 1
      status: resolved
    - key: calibration-doc-target-messages-derivation
      rounds:
        - 1
      status: resolved
    - key: master-stencil-report-shape-omits-batch-gate
      rounds:
        - 1
      status: resolved
    - key: weights-field-docs-stale-for-dag-profile
      rounds:
        - 1
      status: resolved
    - key: run-doc-comment-omits-batch-gate-section
      rounds:
        - 1
      status: resolved
    - key: previous-batch-line-failed-gate-no-unrelated
      rounds:
        - 1
      status: resolved
    - key: config-keys-named-without-module
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1's keys are all resolved on the round 2 review's account, the two gating ones included:
red batch gates now survive a replaced digest, and the run-end summary section is tested.

Round 2 raised one new key.
The refitted `dag` profile weights are named by their last segment in the calibration doc's fit section
and in a doc comment in `internal/batcher/doc.go`, against `PATTERN-config-key-names`.
The finding text fixes the full names, so the correction is mechanical.
No key has recurred.
