# Card 19 — reedcli-redundancy-cut

**Edit:**
- `internal/reedcli#`

**After:**
- `7-reedengine-strand-lifecycle-flow`
- `11-reedengine-redundancy-cut`
- `12-reedcli-window-decisions`
- `13-reedcli-tented-and-validator-tables`
- `15-reedcli-window-flow`
- `16-reedcli-recovery-flow`
- `17-reedcli-cli-lifecycle-flow`
- `18-reedcli-watchdog-flow`

**Intent:**
The one deletion card of reedcli, by the redundancy report (the record's added-after-Discussion decision).
It deletes narrow tests and unused helpers only; no production code changes.

1. Run the report over the package as the overview's `## Shared Decisions` gives the command:
   `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/reedcli -out .scratch/test-redundancy-test-cut-reed.md`.
   The report file is not committed.
   Its evidence is the run's stderr line `redundancy: internal/reedcli (<n> tests)` and the report's candidate list for the package.
   When the session refuses the run, ask the parent to run it and take the stderr line and candidate list from its answer.
2. Delete each test this first run lists as removable, and no other report candidate, whose rule a kept table row or flow subtest holds (D7), read before deleting it.
   A test carrying `//testtiming:keep` (`TestPlanSessionDiff`, `TestSessionsAreIdle`, `TestWatchdogDefaultTiming`, `TestWaitParentExit`)
   is deleted only when its replacement row or subtest asserts what the marker's reason names (D7).
3. Delete, whatever the report says, the tests D7 names; each rests on the kept subtest or row named beside it, not on the report:
   `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` with its file `smoke_lifecycle_windows_test.go`,
   which reedengine's sole-strand subtest (card 7) covers with its add after the removal; its psmux run on Windows is given up (D7);
   `TestSmokeSwitchDeclinesStencilSeedPass` with its file `smoke_switchseed_test.go`, which asserts only an empty stderr (D7);
   the rule cases of `TestStatus_ReportsRetiringPerStrand`, whose retiring key card 17's flow asserts (D7);
   and any test of `agentname`'s naming or `shell`'s quoting rules.
4. Keep, whatever the report says: the tier0 tables and the scripted flows `TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal`
   and `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping`, trimmed where a row repeats another;
   `TestRemoveDetach` with `fakeStrandOps`; `TestWorktreeRootGoneAndHubIsLiveDir`, a critical past fault (D7);
   cards 12 and 13's tables; the flows of cards 15 to 18; and `TestSmokeClaudeResumeRecallsCodeword` at tier3 (D6).
5. Delete every helper and fixture nothing uses after the deletions (D7), including the OS-suffixed `smoke_procalive_*_test.go` files when `processGone` goes,
   and every test file left with no test function.
6. Run the report again.
   Every report-driven deletion of step 2 is checked against the first run's `Removable` set; one that was not in it is restored.
   A test newly listed under no coverage carries the reason from its own run: read it, and fix or restore a test listed as `failed`.
   The `Removable` set is what the tool judges deletable together with every other test kept (`cmd/testtiming/redundancy.go`, `verdict.removable`),
   so it vouches for step 2 alone.
   What shows that no rule lost its last holder is the read of each deleted test against the kept row or subtest that holds its rule.
   The commit message lists the deleted tests, names that row or subtest beside each deletion outside the `Removable` set,
   and quotes both runs' stderr lines and the removable set.
7. Take D8's after figures, as the overview's `## Shared Decisions` gives them:
   one uncached run of tier1 and of tier2 for each of `internal/reedengine`, `internal/reedengine/render` and `internal/reedcli`,
   `lym gate test --no-carry --tier <n> ./internal/<pkg> -- -count=1`, then `lym gate report`,
   each package's `latest.measured` matched to that run's own `tier_runs` entry, and `wc -l` over each package's `_test.go` files at the merge base and the head.
   The commit message states D8's before table and the after figures beside it, with the run's host,
   so the change description takes them from it.

The guards that name reed test paths stay true: `cmd/lym/tiersleep_test.go` exempts `barpush_test.go`, which stays,
and `cmd/lym/cwdmutation_test.go` lists `cli_integration_test.go`, which stays.
`internal/reedcli/doc.go` names no test.
A grep of every kept `.go` file of the package, test files included, and of `internal/webstercli/cli_tmux_test.go`
for each deleted test name and each test file name this card or an earlier one deletes finds nothing,
or the citing comment is corrected in this card.

**ImpactSummary:** test-only deletions across reedcli's test files, chosen by the redundancy report and D7's named tests; no production code or exported surface changes.

**Commit:** 19: reedcli: delete the narrow tests a kept row or flow covers
