---
round: 2
focus:
  - "internal/gatecli: the diff removes the TestGreenRunRecordPass row 'an uncommitted edit made during the run records nothing'. Does a test still drive stillOnTree in internal/gatecli/green.go (which reads verifytree.DirtyPaths) with a dirty worktree, such as a step in TestGateTest_ScopeFlows in internal/gatecli/scopes_integration_test.go, and would that test fail if the dirty result were ignored?"
  - "Commits 494f7201b, 31acab23f, 6331fab31 and 291751248 remove test assertions: the printed narrowed line of an explicit-target marked call (printed from internal/gatecli/only.go), the NoApproval way-forward words and the farm shortage row's recorded shortage, the fixed phrases of gateLoadRefusal, and the heading order, title, empty-report 'no data' and '- sleep: ' checks of two render tests. For each, is it held as tightly by another test, or does its commit carry a Loosened-Check trailer with a measured cause, and has the run's parent ruled on it in the decision record?"
---

The entries cover the lost coverage and the removed assertions. A change that answers either one is new text that needs a fresh read.
