---
round: 2
focus:
  - "internal/gatecli/nestedmodules.go, nestedModuleDirs, with the scopeKinds registry in internal/gatecli/scopekind.go and the doc text in internal/gatecli/doc.go: for which scoper rows (none, dotnet, python, typescript, rust, go) is the line naming unrun nested Go modules printed, does that match the decision record, and do the doc comments agree with the code?"
  - "internal/gatecli/farmchoice_test.go, TestPlaceTier_FarmRequestLostWithTheFarm, the refusing fake's farm func, with lostBriefly and awaitPeers in internal/gatecli/farmchoice.go: would the refusing case fail if lostBriefly ignored a farmRefusal, and does the case still end in both orders of the periodic read and the failure's read?"
  - "internal/gatecli/nestedmodules.go, nestedModuleDirs: is there a test that reads a go.mod from disk under the none scoper and would fail if nestedModuleDirs returned empty maps there, rather than one that sets unrunNested by hand?"
---
