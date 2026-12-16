---
round: 1
ledger:
  - key: orchcase-foreign-orch-pause-ran
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: refusecaller-drops-beam-chain-read-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW design findings. F1 (`orchcase-foreign-orch-pause-ran`): a foreign beam orch's hub-wide pause of a sandbox hub is reported as `OrchRanPause`; the fix adds a hub shortname to `tenderengine.Deps`, which changes an interface. F2 (`refusecaller-drops-beam-chain-read-error`): a failed beam-chain read is masked by a failing sandbox check; the fix is a local error-handling correction. Neither is gating at LOW, so the loop converged.
