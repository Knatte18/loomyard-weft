---
round: 1
ledger:
    - key: headonorigin-repeats-tracking-ref-literal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: lint-only-failure-reads-as-no-test-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: deploy-retry-overwrites-first-deploy-log
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-land-row-missing-push-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stale-failure-record-comments
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open: a BLOCKING literal-versus-constant violation in `HeadOnOrigin`,
a MEDIUM misreading of lint-only gate failures, a LOW deploy-retry log overwrite,
and two LOW consistency gaps in the overview and two comments.
