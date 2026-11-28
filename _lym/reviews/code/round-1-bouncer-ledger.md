---
round: 1
ledger:
  - key: card-fixer-subtest-rerun-runs-nothing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card-fixer-no-rerun-for-non-test-failures
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card-fixer-rerun-misses-nested-module
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: test-help-omits-gate-card-guard-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: guardstep-comment-stale-for-card-key
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-card-vet-and-forced-guards-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-omits-card-scope-meaning-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reports the card scope change itself as correct for the cases traced.
The gating defects are in the new card-fixer re-run instruction in `gatefix-body-card.md`:
a subtest re-run that matches nothing yet passes, and no re-check route for failures that are not one named test.
The same line also misses nested modules.
The rest are stale help and comment wording, two untested `--gate card` behaviours and an incomplete `## Merge danger` section.
