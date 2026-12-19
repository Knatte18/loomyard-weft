---
round: 1
ledger:
  - key: summary-figures-miss-after-package-costs
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: summary-after-run-no-dotnet-test-evidence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-unrun-changed-tests-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dotnet-probe-comment-counts-starts
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review found no defect in the code's behaviour across the three test-only commits.

Open items:
- The description's figures lack the after `package_costs` CPU figure and pair an older before figure with the new runs.
- The after column shows no evidence that the changed .NET tests ran.
- Two changed tests the verify call left unrun are not named. The review ran them on the branch and both passed.
- The `dotnetProbe` doc comment states a count of dotnet starts.
