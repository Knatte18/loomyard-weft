---
round: 1
ledger:
  - key: skipped-rerun-misses-killed-or-reskipped-cost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: report-help-text-omits-new-fields
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cached-local-run-counts-tests-without-binary
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings. The gating one is that skipped_rerun's Tests and Binaries count only closed packages and passed or failed tests, so killed or re-skipped local runs go unrecorded. A cached local run, which records tests with no binary, shares the fix site. The report help text no longer names the new fields, although summary.md says it does.
