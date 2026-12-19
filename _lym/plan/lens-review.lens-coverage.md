```yaml
lens: coverage
outcome: reported
```

Coverage lens review of the cut plan, read against the decisions and acceptance criteria of `_lym/discussion/decision-record.md`.

**Findings**

1. **MEDIUM — D2 and its acceptance criterion; D5's rule for values Go fills in (card 3).** Card 3 drops the dotnet segment where tier1's filter `TestCategory=Slow` selects no class. After that, no test reaches the gatecli side of the filtered no-test outcome.
   - The dropped segment asserts the printed line "selects none of the test classes the change reaches, so tier1 runs no test", with the tier name Go fills in. It also asserts that tier1 ran nothing (`internal/gatecli/scopes_integration_test.go`, the step at 727, its lines 36–40).
   - `TestDecideTierShare` returns only an enum. The line stays rendered in `shareUnderTierFilter`, and the `AnySelected` fact is computed there through `dotnetimpact`. A wrong fact or a lost line would pass every planned test.
   - The kept segments reach only `AnySelected=true` (the `--filter` segment) and the shared-type path. The tail segment at 74–77 runs tier1 whole before the filter rule applies.
   - D2's criterion says the rows hold "the cases the deleted tier1 steps asserted". The line and its values are among them.
   - Fix: keep the segment, or cut it only to the line and the empty tier1 run, rather than dropping it.

2. **MEDIUM — D4, "A narrow `tier1` test becomes a step of a kept flow, or goes when a row of D2 covers its rule".** No card carries this for most narrow tier1 tests. None of these is folded into a kept flow, judged for deletion, or given a stated reason to stay:
   - `TestGateTest_UnsetDirFollowsTheAnchor`, `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs`, `TestGate_ARefusedTenterStartRunsNothing` and `TestGateRunner`;
   - `TestGateCardVerify`, the `TestCardDependents_*` and `TestImportersOf_*` tests and both `TestScanGuards_*` tests;
   - `TestExitCodeOf`, `TestFailureReport_ReadsARealRepository`, `TestRunTierStrayFiles`, `TestRunInvocationsCoveredTierShares` and `TestBuildWorktree_*`;
   - `TestGateTest_DetachedRun_OutsideAHub` and the other `tierrun_spawn_test.go` tests.

   Card 11 judges only the redundancy run's removable list and one test from its "no coverage" list. The exploration found some of these to be row candidates, such as the dir resolution and the pure `findCard` refusals.

3. **MEDIUM — D4, the listener tests (card 9).** D4 says the listener-leaser and listener-config tests of `farm_test.go` go "into one table". Card 9 makes two tables (`TestListenerLeaserFarm`, `TestListenerConfig`) and says so in its Intent, but no parent decision records the departure.

4. **MEDIUM — D4, "the rows of `TestComputeTiming` that reach the same branch with the same outcome go" (card 14).**
   - Card 14 drops one row and states that "No other row reaches the same branch with the same outcome as another". The exploration grouped the rows by name only and never read their bodies.
   - `internal/reportengine/timing_test.go:1088` and `:1100` both leave a branch out with no finding and assert the same thing: `len(got.Runs) != 0 || len(got.Findings) != 0`.
   - The card's claim is unread, and that pair is a likely duplicate it never weighs.

5. **MEDIUM — D7, "the merge base the landing has" (card 1).** Card 1 reads the before lines and the top-level counts at the merge base as it stands when card 1 runs. Card 15 never reads them again.
   - If the run merges its parent, the landing's merge base moves, and card 1's figures are then read against a different operand than the one the record names.
   - D1's acceptance criterion compares against the landing's merge base too.
   - Fix: read the before figures in card 15, at the merge base as it stands then.

6. **LOW — D6, the redundancy run's operand (card 14).** D6 names one run form for each package: `-pkg ./<package> -out .scratch/test-redundancy-test-cut-gate-report.md`. Card 14 writes `.scratch/test-redundancy-reportengine.md` instead. A narrower run splices its own package's section into one file, so the record's single file holds both packages.

7. **LOW — D3 review criterion, "no other test file declares a hub seeder, config writer or step runner" (card 2).**
   - These helpers stay in their own files: `strayRequest` and `strayRun` (`strayfiles_integration_test.go`), `verifyCard` (cardverify), `editRedFirstCalc`, `writeDotnetFixture`, the `pythonCallFixture` and `typescriptCallFixture` methods, and `runInDir`, `runPytest`, `runDotnetProbe`, `runTierShell` and `runBuildShell`.
   - For reportengine (card 12), `wakeRun`, `motifRun` and `exactRun` stay outside `fake_test.go`.
   - Card 2 gives no reason for any of them.

8. **LOW — D4, the tier0 folds (cards 5 and 6).**
   - Card 5 folds two of the four CLI-refusal tests of `cli_test.go`.
   - Card 5 also moves the target-list and target-path tests into `testtargets_test.go` without folding them into a table.
   - Card 6 puts the VSTest rows in `TestCounters`, not in the reader table.
   - D4's examples `TestEmptyTierFailure` and `TestHostBusyShare` get no stated outcome on any card.

9. **LOW — D5, `TestGateLoadRefusal_NamesTheStepAndTheWayForward` (card 11).** Once the fixed phrases go, several rows assert only `/x` or the error text. A row's branch is then no longer told apart from another's: "no git worktree" and "hub has no gate config" would both pass on `/x` alone, so a wrong branch passes. Each row needs a value Go fills that is its own, or the `wantLoadErr` check.

10. **LOW — D7, how card 1 counts tests.** `^func Test` also matches fixture source inside raw strings: `TestPasses`, `TestFails`, `TestDir`, `TestSeesTheWorktree`, `TestBlocksOnTheFarm`, `TestUses` and `TestHoldsOnTheFarm`, as the exploration listing shows. The count of "top-level test functions" is therefore too high by those seven. Before and after are equally off unless a card removes a fixture.

**What holds**

- D2's peer stay-here rows (card 10) match `peerCause`'s format.
- The alice refusal in `TestFarmPair` reaches `internal/gatecli/farmssh.go:147–148`, whose text is the same for any user other than the farm user. Card 10's substring holds.
- D1, D5's kept tests, D8's keep-reason update in card 13, the `//lym:only` keys, and the order against `farm-keep-runs-on-septim` are each carried by a card.

**Further tool calls**
- Grepped `internal/gatecli/*.go` for "logs in as", to confirm the refusal text card 10 asserts for a non-root user.
- Grepped `internal/`, `pattern/`, `docs/` and `cmd/` for the names of the tests the plan deletes, for D8 references not yet read.
- Read `internal/gatecli/farmssh.go:140–150` and the dotnet segment of `scopes_integration_test.go`'s step at 727, to see which check the segment card 3 drops asserts.
- Read the rows at `timing_test.go:1088–1140` and `1397–1435`, to check card 14's claim about duplicate rows.
- Grepped the `spawned` lines of `internal/reportengine/timing*.go`, to find the branch the arbiter-attempt rows reach.
- Read `internal/reportengine/timingwaits.go:405–440`, the branch both arbiter rows reach.
