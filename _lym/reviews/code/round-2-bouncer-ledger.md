---
round: 2
ledger:
  - key: down-farm-probe-reason-not-in-gate-status
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: namespace-probe-error-path-untested
    rounds: [1]
    status: resolved
  - key: probe-exit-5-untested
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: closed-port-non-timeout-error-misreported
    rounds: [1]
    status: resolved
  - key: closed-port-accepted-branch-untested
    rounds: [1]
    status: resolved
---

Round 2 resolved three keys: the namespace probe error path, the closed-port non-timeout error report, and the accepted closed-port branch.
Two keys stay open.
`down-farm-probe-reason-not-in-gate-status` needs the no-farm reason in `State.DownReason` to cover a farm whose server refused to start; the review's fix names the exact string, so it is a local correction.
`probe-exit-5-untested` needs a test-only way to fail `SelfCheck`, which changes the function's signature and adds a flag, so its fix needs a fresh review.
