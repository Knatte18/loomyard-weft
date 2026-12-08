---
round: 2
entries:
  - key: shared-type-change-narrows
    status: closed
    finding: F1
    reason: "a4eb94704 and 3f51c73bb: narrowTiersByDir makes a dotnet share of more than one test project whole with a printed reason, the four named texts state the rule, and TestGateTest_ScopeFlows asserts the two-project case."
  - key: added-comments-name-keys-bare
    status: closed
    finding: F3
    reason: "a4eb94704: the three named doc.go lines and the two named scope.go doc lines write gate.tiers.<tier>.diff_only or gate.tiers.<tier>.shared_build in full."
---
