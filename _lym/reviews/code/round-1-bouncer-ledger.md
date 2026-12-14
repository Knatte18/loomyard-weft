---
round: 1
ledger:
  - key: overview-policy-omits-hub-dir-read
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: foragent-hub-dir-row-tautological
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW consistency findings and nothing gating, so the loop converged.

- `overview-policy-omits-hub-dir-read` (F1): the paragraph in `docs/overview.md` on the shipped agent policy names neither `hub_dir` nor the read-only grant on the hub directory.
- `foragent-hub-dir-row-tautological` (F2): the `SetsTheHubThatHoldsTheBolt` row in `internal/tenting/tenting_test.go` computes its expected `hub_dir` the way `forAgent` does.
  The review notes that the tier 1 test checks the value independently.
