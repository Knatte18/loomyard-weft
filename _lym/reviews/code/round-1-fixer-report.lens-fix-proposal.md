```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out for F1 and F2, through the fix-proposal lens.

**MEDIUM — `_lym/landing/summary.md`, "Eight tests that each built a hub now share two rigs"**
- The summary says six landing tests became subtests over one rig.
- The code merges five: `LandsOnlyAFlaggedBeam`, `MarkReadyCommitsAnUncommittedFlaggedRecord`, `FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`, `PullRequestRecordedReadsTheBeamLandingRecord` and `LandNoticeReadsTheRunsWorktreeLayer`.
- `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` stays a top-level test with its own `landingHub` rig. The same bullet says so two lines later.
- "Six" and "Eight" therefore contradict the bullet's own last sentence. The count should be five landing tests and seven in all, or the bullet should drop the numbers.
- The same bullet pins a tally, which the prose rules discourage.

**LOW — `_lym/landing/summary.md`, Measurements text**
- The final rows now carry "not taken" in the go test column, and the base rows keep their go test figures. The summary says that column is not comparable, yet the walls (14.4/27.4 s base against 8.9/23.6 s final) come from different methods and are still read side by side.
- "Run 2 … ran under external load on the shared farm host" has no supporting figure now. The earlier text cited the re-exec test going from 3.9 s to 12.2 s.
- Final run 2 (23.6 s) is slower than base run 1 (14.4 s), so the claim that the 10 s target was reached rests on one run.

**LOW — F2, `dobbydeps_integration_test.go` and `dobbynoticestamp_integration_test.go`**
- The proposal couples subtests through the rig's state, so a failure in an early subtest can cascade into later ones. If the first land subtest fails before `MarkReady`, the rig stays unflagged.
- I found no such cascade, because `MarkReady` writes its own record and each later subtest sets its own state.
- The second orch-mail subtest reads only the mails posted after the first, via `postedMails(...)[postedBefore:]`. Its exact-list check is now a suffix check, which is no looser while the first subtest runs first.
- The one-test-per-behavior rule still holds, since the assertions are kept.

**F1 (`report.md` preamble and `README.md` index entry)**
- The two outcome texts are identical and start with `open;`, so I found no case where the proposal is wrong.
- The wording "folding tests that each built a hub into subtests over shared rigs" is accurate for the seven tests folded. It does not claim the package's other per-test hubs are gone.

Throwaway repositories created: none.

Tool calls made: none. My context already held every file and edit.
