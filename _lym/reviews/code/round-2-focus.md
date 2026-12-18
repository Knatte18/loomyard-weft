---
round: 2
focus:
  - "internal/battencli against the Goal and the Added-after-Discussion measurement entry (group tests by the hub they need, fold repeated verb runs): for TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn (internal/battencli/dobbyruns_integration_test.go:222), TestBeamLanding_ReachesWorktreeCreateSkip (beamland_integration_test.go:32), TestReviewTask_PairStandsWhileOriginHoldsTheBranch, TestNoticesReachDriversParent, the TestBattenIntegration_Rows subtests and TestWorktreeCreate_ForksFromTheBeam, was each restructured or does the change description give a true reason why it stays?"
  - "internal/fabriccli verb runs in TestCommand_AdoptRemoteWeftScenario, TestCommand_HubMutationScenario and TestCommand_AddAndReconcileOverOneHub (named in docs/research/test-git-call-sources.md:178-190): are repeated runs folded, or does the description state per scenario why they stay?"
  - "Any test restructured since commit range start f2383044342cdb68ad5cf5f7a0632bd26112a2ba: does every exit-code check and assertion the base tests made still run, including `lym fabric remove` of a pair after `unwire --apply` in internal/fabriccli/hubmutation_integration_test.go (PushAndUnwireATaskPair), and does a Loosened-Check trailer name any check that was dropped?"
  - "docs/research/test-git-call-sources.md (outcome near line 16), its index entry in docs/research/README.md and _lym/landing/summary.md: do they agree with the diff on what was and was not restructured in each of internal/battencli and internal/fabriccli, and do the figures they quote match the measured tree and name their source?"
  - "Test headers and doc comments in internal/fabriccli (anchor_integration_test.go:5 and TestCommand_Anchor, removelanding_integration_test.go:470, hubmutation_integration_test.go:2, mergescenario_integration_test.go:2): do they describe which steps share a hub and which copy their own?"
---

The entries follow the open gaps: battencli's scope, fabriccli's verb runs, assertion preservation, and the text that describes the change.
