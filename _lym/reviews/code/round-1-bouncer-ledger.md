---
round: 1
ledger:
    - key: farm-gate-misses-tenter-skip
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: recording-tests-via-helper-missed
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unrun-report-misses-uncovered-package-or-held
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: unrun-report-names-guard-run-test
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: fallback-way-forward-names-no-package
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: vetstep-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened six findings.
The BLOCKING one is that the farm gate's missing-capability matcher does not match the host git tests' "tenter does not enforce here" skip, and the change description claims that case already held.
The MEDIUM one is that recording tests are found only through their own file's imports, so tests that replay through a helper in another file are missed.
Three LOW findings concern the unrun-edited-test report and its printed way forward, and one NIT is a stale comment.
