---
round: 2
ledger:
  - key: realigned-mark-trusted-before-entries-committed
    rounds: [1]
    status: resolved
  - key: over-cap-stuck-lost-after-mark
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: untested-real-entry-recording
    rounds: [1]
    status: resolved
  - key: untested-fill-realign-seams
    rounds: [1]
    status: resolved
  - key: untested-real-hub-recapture
    rounds: [1]
    status: resolved
  - key: untested-fixer-attempts-separation
    rounds: [1]
    status: resolved
  - key: untested-plan-gate-findings-filter
    rounds: [1]
    status: resolved
  - key: realign-range-silent-fallback
    rounds: [1]
    status: resolved
  - key: undecodable-attempt-record-double-way-forward
    rounds: [1]
    status: resolved
  - key: drift-help-omits-dependency-await
    rounds: [1]
    status: resolved
  - key: untested-run-ahead-align-paths
    rounds: [1]
    status: resolved
  - key: untested-recapture-failure-paths
    rounds: [1]
    status: resolved
  - key: untested-record-realign-error
    rounds: [1]
    status: resolved
  - key: untested-resume-after-capture-halt
    rounds: [1]
    status: resolved
---

Round 1 opened every key, two on state lost on re-entry of Dependency-Await and the rest on a range fallback, a doubled way forward, help text and test coverage.
Round 2 resolves all of them but `over-cap-stuck-lost-after-mark`.
Its round-1 fix covers the error, ended-context and failed-commit cases.
The crash window between clearing the over-cap reason and shed persisting the Stuck remains.
The proposed fix adds a record key and a row seam, so it is `design-wrong`.
