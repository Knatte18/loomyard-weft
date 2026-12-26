---
round: 1
ledger:
    - key: repeated-import-passes-refused-edit
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: timed-start-records-named-issue-as-new
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unvetted-refusal-omits-earlier-reading-rule
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: malformed-waiting-record-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-edit-read-untested-on-import
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: overview-package-lines-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: realgithub-test-header-one-repository
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 reviewed the single commit `a238222db`, which refuses a vetted import of an issue edited since the operator read it.

The two gating findings both concern the time an edit is judged against. A refusal moves that time forward, so an identical repeat passes. A timed start gives an issue named earlier but absent from the waiting record the time of that start.

The rest are a refusal text, the recovery from a malformed waiting record, one missing test, and two stale descriptions.
