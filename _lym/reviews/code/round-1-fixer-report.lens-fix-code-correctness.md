```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed, through the fix-code-correctness lens.

**LOW. `ABatchLeavesOutEveryMemberThatCannotLandAndLandsTheStandingOnesUpToItsSize` (`finalize_queue_batch_test.go`)**
- Only one of the nine causes it plants was shown to fail when its read was broken: `PauseCovered` forced to false made `paused` land.
- Nothing shows the other causes fail when broken: dead owner PID, moved head, behind-origin, foreign parent owner, unjudged pull-request mode, ended, `elsewhere`, `blocked`, `homeless`.
- Each has its own assertion (the left-out loop checks `parentHolds` and `requireOutcome`), so the test probably catches them, but the `memberLandingDeps` coverage the finding asks for is shown for the pause read alone.
- Evidence: the red-check run's `landingdeps.go` break and its failure at `finalize_queue_batch_test.go:321` and `:323`, both naming `paused` only.

Everything else I traced held, and I read no further files:
- **`replacedDecisionRecord` break (`driftwiring.go`):** entries after the break stay zero, so `NamesRecord` is false for them and `NewestReplacedRecordCommit` skips them. An empty `sinceHead` still breaks at the newest naming commit, and `err` is the one declared above the loop.
- **F5 step:** `merge --no-ff tip` after `reset --keep HEAD~1` makes `HEAD` carry `tip` through its second parent, so the push, `settleRefused` and done write follow. The run passed at tier1, and the broken `Carries` read made it fail at `parentpush_integration_test.go:385`.
- **F3 and F4 phases:** both failed under their breaks, at `finalize_queue_batch_test.go:409` and `finalize_queue_bisect_test.go:217`.
- **Batch size in the F2 phase:** the size `1+len(standing)+len(pairs)+len(beams)` is 12. `late` stays out only if every other taken member counts toward it, and the passing run confirms `late` stayed out.
- **`runsHubStartStates` trim:** every `newRunsFixture` caller found by grep in `internal/loomcli/*_test.go` has a matching state.
- **`plainPushRunSlugs` rename:** its two uses compile, and `go vet` of the three packages was clean.
- **F18 literals:** the red-check on `ownerBlocker` wording failed both rows.
- **`ReceiverWorktrees` test:** it fails with the broken helper.
- **`runRecordSeedResume` and `runReseededArrasResume`:** they share `follow`. The re-seeded arras scenario failed under the resume-message break and passed clean at tier2.

Throwaway repositories created: none.

Further tool calls: none.
