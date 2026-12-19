---
round: 1
ledger:
    - key: lacked-commit-test-hand-writes-git
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: gate-names-merge-but-never-merges
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: lacked-ignores-parent-branch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: one-landing-commit-per-tier
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: summary-says-change-merges
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: failed-existence-read-counts-as-lacked
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: ended-rise-records-raising-landing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: test-speed-background-omits-merge
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: report-doc-omits-lowered-by
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: verdict-doc-old-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: two-way-door-over-record-formats
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: uncommitted-merge-reads-as-lacked
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opens twelve keys. The central ones concern how the gate decides that a branch lacks a baseline's landing:

- No test drives the real ancestry read.
- The read does not check that the parent branch holds the commit.
- One commit per tier can name a landing that never set the measure that rose.

Whether naming the merge satisfies the Change, without the gate merging or judging against the merge base, is a decision for the run's parent.
The remaining keys are smaller correctness edges and doc or change-description mismatches.
