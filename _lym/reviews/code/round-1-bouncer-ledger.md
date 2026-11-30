---
round: 1
ledger:
  - key: stalled-fetch-classed-as-local-failure
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: bolt-pull-reports-local-failure-as-unreachable-origin
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: records-fetch-failure-path-and-sentinel-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fsck-fallback-and-tracking-ref-scan-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-misstates-first-pass-exit-handling
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: catchup-wait-failed-doc-omits-local-fetch-cause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened every key above.
The reported case, a corrupt code-store tip, is judged fixed by the review.
The open concerns are the failure classification around it (a stalled fetch, and the Bolt pull that runs earlier in the same catch-up),
test coverage of the other paths, and two texts that describe the behaviour inaccurately.
