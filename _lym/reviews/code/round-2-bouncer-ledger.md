---
round: 2
ledger:
  - key: missing-capability-skip-covers-one-peer-only
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-omits-new-skip-reasons
    rounds: [1]
    status: resolved
  - key: cost-measure-projected-not-read-from-report
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: uv-skip-reason-not-last-printed-line
    rounds: [1]
    status: resolved
---

Round 1 raised four findings, one of them gating: the skip-reason selection covered only the phrases seen on one peer.

Round 2 resolved the farm doc's list of reasons and the uv skip's last printed line.
Two remain open.
The selection still misses two host-property skip phrases, now LOW.
The landing summary's Cost section has not yet been rewritten to the arbiter's ruling, which settled the earlier choice and fixes the wording, so the fix is now mechanical.
