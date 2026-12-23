---
round: 2
focus:
  - "In TestGateTest_ScopeFlows (internal/gatecli/scopes_integration_test.go), the folded step that makes a dotnet --card call with a member glyph target: does the tree at the time of that call let the step tell a scope derived from the card's target (Lib#Circle.Area) apart from a scope derived from the diff, as dotnetScope and diffScopeByDir in internal/gatecli/dotnetscope.go would each produce it?"
  - "The task's board entry says to build the live farm, the hub and the worktree fixtures once for flows that can share them. TestFarmLeaseFlowsOnOneLiveFarm and TestFarmWorktreeFlowsOnOneLiveFarm (internal/gatecli/farmrun_integration_linux_test.go) are two flows to look at: is the live-farm part of that sentence now met by the diff, or settled by a ruling in the decision record's Rulings section or an added entry? If the diff changed those flows, do the assertions of both still hold on whatever they now share?"
---

The entries name the two places where round 1 left a question open.
