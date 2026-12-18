---
round: 1
ledger:
  - key: other-host-cpu-rerun-unjudged
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-test-speed-misses-loaded-host
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: testdata-edit-reads-as-no-test-change
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cpu-factor-comment-misses-loaded-host
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-busy-host-claim-unquoted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cleared-count-rise-unreported
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: small-baseline-prints-zero
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 filed seven findings: three MEDIUM, four LOW, none BLOCKING.
The one gating finding is the testdata-only edit that the budget line and stop report as no test file changed.
The other MEDIUM findings are a CPU rise re-run on another host that stands without being judged, and a `PATTERN-test-speed.md` cost rule that omits the loaded-host exception.
