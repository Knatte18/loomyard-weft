---
round: 1
ledger:
  - key: stencil-package-cut-unranked-against-mechanical-work
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: cost-runs-accepts-any-run-figure
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-approval-omits-cost-signals
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: parts-bound-detail-reads-past-the-digit
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round.
The review raised one MEDIUM consistency finding on the stencil's package cut, which stays unranked against the mechanical-work rule and the three-part bound.
It raised one LOW design finding: cost-runs accepts any `<N> runs` figure in the cost line.
It raised one LOW consistency finding on the orch approval text and one NIT on the bound detail's wording.
Each finding's text gives its exact fix, so each is mechanical.
None gates, so the loop converged.
