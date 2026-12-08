---
round: 3
focus:
  - "Ruling arbiter-r1-a69d77 asks that a dotnet diff_only or low-risk share selecting classes in more than one test project keep its directory group's tiers whole. Does narrowTiersByDir (internal/gatecli/scope.go) do so, with a printed reason, while the python and typescript kinds, the computed, --base and --card forms and Finalize's --diff call keep their rule?"
  - "Is that rule stated in the narrowTiersByDir doc comment, the gate.tiers.<tier>.diff_only line of internal/gateslot/template.yaml, the dotnet paragraph of internal/gatecli/doc.go and the Design decisions of _lym/landing/summary.md, with no text left saying a widely used type narrows?"
  - "Does the dotnet step of TestGateTest_ScopeFlows (internal/gatecli/scopes_integration_test.go) assert that an edit selecting classes in two test projects runs the diff_only tier whole on a --gate finalize call?"
  - "Does every comment and doc line the branch adds or changes, in internal/gatecli/doc.go and internal/gatecli/scope.go among others, name each config key in full as PATTERN-config-key-names asks?"
---
