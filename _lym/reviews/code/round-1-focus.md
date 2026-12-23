---
round: 1
focus:
  - "internal/gatecli/scopes_integration_test.go, every removed or folded step of TestGateTest_ScopeFlows: for each assertion and refusal the old step made, which kept step or table row drives the same case through the same verb? Include each row the 142a3384b message and its Loosened-Check lines name (tiers_test.go, TestWithEditedTiers, DecideFilteredShare_NoTestsWithNoSharedBuildIsEmpty, gatecore/scope_test.go): read it and settle whether it holds what the message says."
  - "scopes_integration_test.go, the two-tier step that leaves a tracked file edited and then commits it: would a break in the dirty-paths read alone, or in the HEAD-tree read alone, still fail the step, as the two separate steps would have?"
  - "scopes_integration_test.go, the merged steps (held tests with marked key, dotnet computed with --card, the replaced-module step with the no-parent and none-scoper cases): does a later call now run over state an earlier call left (config, plan, edits, green records, run records) so that its assertion can pass for another reason?"
  - "rig_test.go reset and primeChanged: does any step or helper change the prime (files, commits, plan, refs) other than through commitOnPrime and editPrime, so that the change reaches a later step?"
  - "test_integration_test.go, the detached-runner and BuildWorktree steps on the shared hub: what do earlier and later flows leave in or read from that hub (run records, wait records, gate config, the untracked source.txt, green records), does each assertion still tie to its own step, including record.Start.After(stepStart), and do the file's comments still describe the fixtures?"
  - "green_integration_test.go, redfirstpython_integration_test.go and redfirsttypescript_integration_test.go: with one repository or hub per table and rows in turn, what state carries between rows (untracked and uncommitted files, build output, venv, node_modules, extra commits, fabric), and does every row still test what its name says, also when run alone by a -run filter?"
  - "farmroute_integration_linux_test.go: does the marker file keep the beside-farm row's ordering claim intact and leave the assertion able to fail? Does the shared clean repository (sync.Once, lymtemp directory) behave when its first use fails, and is it removed as its comment says?"
  - "Claims in the commit messages and _lym/landing/summary.md (the before/after table of tests, processes and git calls, 577 to 474 git processes, 'guard the same risks', 'No row is removed', 'No test is removed'): does the diff bear each out, and does the report meet the answer key's Check section and its start-from-a-measurement line?"
  - "docs/research/test-cut-fault-study.md and docs/research/README.md: do the added outcome lines state what was done, and do the changed lines follow the repository's markdown line rules?"
---

Seed pass: nothing has been judged yet.
The change touches only tests and two research docs, so the weight lies on whether each removed or shared setup keeps what it guarded.
