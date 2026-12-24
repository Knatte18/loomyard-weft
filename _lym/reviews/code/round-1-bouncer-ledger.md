---
round: 1
ledger:
  - key: rust-trailing-comma-layout-restored
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: rustfmt-rewrites-child-modules
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: rewrite-report-and-details-names-clash
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: checker-commits-area-with-changed-code
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gate-format-description-omits-rewrite-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: check-notes-miss-unformatted-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pilot-commit-timing-contradicts-section-3
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: post-gate-fixes-not-formatted-or-committed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-comments-describe-old-handover
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no earlier keys exist.
The gating findings are in two places: the formatting done by `lym rewrite check` (Rust commas, rustfmt's reach into other modules) and the coordinator spec's text (file names across plans, what a checker may commit).
The remaining five are lower-severity gaps in descriptions, notes and the coordinator text.
