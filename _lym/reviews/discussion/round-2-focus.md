---
round: 2
exclude_lenses: []
focus:
  - "D2 and D4 farm fallbacks: for each rule that TestFallbacksOverAScriptedFarm asserts, which test keeps it after the cut? Check the record against the order of effects in runFarm (internal/gatecli/farmroute.go) and its rerunOnFarm and rerunOnLocalSlots paths, including the order checks runFallbackCase makes on every row, and against the existing tier0 tables in internal/gatecli/farmroute_test.go (TestFarmRerunCause, TestFailOnCarriedToolSkips, TestFarmBar). Also settle what becomes of the second reader of fallbackCases(), TestFarmLeaseFlowsOnOneLiveFarm."
  - "D7 and the D1 criterion: are the before and after figures compared over the same test sets and on the same host, including when the run merges a parent commit that adds or removes tests in either package, or a call skips tests?"
  - "D2 and D5: is every rule whose gatecli step or subtest is deleted held by a test that exists when the deletion lands, including a case farmcore's tables lack? Check the peer stay-here reasons against lymnet/farmcore/peers_test.go and TestFarmBar."
  - "D4 step moves and merges: does each move keep the step's marker keys and skip prerequisites? Check TestAnOwnUserRunnerTakesRunsOverThePeerLink (skips in internal/gatecli/farmlink_integration_linux_test.go) against TestPeerLinkDecidesWhichRunsReachAFarm, and TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree (unmarked) against the finalize-marked live flows."
  - "D5 kept tests: does each kept test fail when the rule the record says it holds is broken? Include TestFarmPair's refusal of an SSH user other than the farm user (internal/gatecli/farmssh.go, internal/gatecli/pair_integration_linux_test.go)."
  - "D6: can every card pass its own test-count gate, and does every test D5 deletes have a stated check, including one the -pkg report does not list at all?"
---

No lens is excluded: the fixes are expected to change D2, D4, D6 and D7, which the lenses of round 1 all touch.
