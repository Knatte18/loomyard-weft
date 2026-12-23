---
round: 1
ledger:
  - key: dotnet-card-step-runs-over-edited-tree
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: live-farm-not-shared-and-not-ruled
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: research-index-semicolon-line-break
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

## Round 1

- `dotnet-card-step-runs-over-edited-tree` (F1): in `TestGateTest_ScopeFlows` (`internal/gatecli/scopes_integration_test.go`), the folded dotnet `--card` call runs while `cs/Lib/Circle.cs` is still edited, so a scope derived from the diff would pass it.
  The review's fix restores the seed text before the card call.
- `live-farm-not-shared-and-not-ruled` (F2): `TestFarmLeaseFlowsOnOneLiveFarm` and `TestFarmWorktreeFlowsOnOneLiveFarm` still start a live farm each.
  The run's parent chooses between accepting the gap and building the shared farm.
- `research-index-semicolon-line-break` (F3): the changed outcome line in `docs/research/README.md` is not broken after its semicolon.
