---
round: 1
ledger:
  - key: red-batch-gate-lost-on-digest-replacement
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: run-end-batch-gate-section-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-omits-weaver
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: stuck-batch-listed-in-gate-summary-section
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: needs-parent-batch-gate-carry-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: calibration-doc-target-messages-derivation
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: master-stencil-report-shape-omits-batch-gate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: weights-field-docs-stale-for-dag-profile
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: run-doc-comment-omits-batch-gate-section
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: previous-batch-line-failed-gate-no-unrelated
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The gating keys are the red batch gate dropped when a later attempt replaces the digest, and the untested run-end write of the summary section.
The first needs a new recorded-state field and new carry rules, so its fix needs a fresh review.
The rest are local corrections: tests, comments, stencil and doc text, the change description, and a commit trailer.
