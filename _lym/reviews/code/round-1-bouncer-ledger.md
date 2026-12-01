---
round: 1
ledger:
    - key: drops-create-plan-read-refusal-way-forward
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: dead-end-recheck-way-forward-untested-overpromise
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: recheck-error-loses-fingerprint-rebaseline
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: recheck-passes-on-dirty-worktree
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: failed-attempt-signature-changes-dropped
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: signature-changes-reach-only-next-batch
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: weaver-signature-changes-no-reader
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: baseline-stop-needs-parent-unresumable
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: merge-danger-door-and-blast-radius
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: cli-recheck-outcomes-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: last-failure-clause-text-unasserted
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: recheck-never-applies-after-parent-merge-in
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: refail-details-lost-when-spawn-refuses
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: colon-repair-rewrites-block-scalar-and-comments
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: colon-repair-misses-signature-fields
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: websterengine-doc-stale-recheck-and-fork-return
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: plan-create-targets-reader-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: next-batch-digest-line-segment-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: recheck-exclusions-and-clearing-unpinned
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened 19 findings, all still open, none recurring.
Gating: F1 and F2 (BLOCKING, `PATTERN-refusal-way-forward`) and the MEDIUM design findings F3, F4, F5, F7, F8, F10, F11.
Non-gating: F6 (scope), F9 (consistency), and the LOW findings F12 to F19.
Four findings change a design or contract and need a fresh review of the fix: F5 (carry signature changes through recovery), F6 (earlier batches' signature changes), F7 (Weaver readers) and F8 (baseline stop wording).
The rest are local corrections the finding text fixes.
