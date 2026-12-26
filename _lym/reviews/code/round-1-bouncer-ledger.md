---
round: 1
ledger:
  - key: no-verdict-farm-attempt-send-figures-unreported
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: manual-tier-help-line-ignores-gate
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (review verdict APPROVED) raised two findings, neither gating.

- `no-verdict-farm-attempt-send-figures-unreported` (F1, `internal/gatecli/report.go`): a farm attempt with no verdict records what it sent, but gets no `tier_runs` row, and neither the help nor `doc.go` says so.
  The review also notes that the send of a budget re-run is left out.
- `manual-tier-help-line-ignores-gate` (F2, `internal/gatecli/cli.go`): the new help line on manual tiers is untrue for a `--gate` call whose key lists a manual tier.
