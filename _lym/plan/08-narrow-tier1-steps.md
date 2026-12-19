# Card 8 — narrow-tier1-steps

**Create:**
- `plan:internal/gatecli#TestCardPackageReach` -> `func TestCardPackageReach(t *testing.T)`

**Edit:**
- `internal/gatecli#TestGateTest_LiveFlowsOverOneHub`
- `internal/gatecli#TestGateTest_DetachedRun_FrontLifeCycle`

**Delete:**
- `internal/gatecli#TestGateTest_UnsetDirFollowsTheAnchor`
- `internal/gatecli#TestGateRunner`
- `internal/gatecli#TestGateCardVerify`
- `internal/gatecli#TestExitCodeOf`
- `internal/gatecli#TestFailureReport_ReadsARealRepository`
- `internal/gatecli#TestRunTierStrayFiles`
- `internal/gatecli#TestRunInvocationsCoveredTierShares`
- `internal/gatecli#TestBuildWorktree_AnswersWhetherTheWorktreeAsItStandsBuilds`
- `internal/gatecli#TestGateTest_DetachedRun_OutsideAHub`
- `internal/gatecli#TestCardDependents_UnlistableModuleKeepsTheCardsPackagesAndSaysSo`
- `internal/gatecli#TestImportersOf_NamesThePackagesWhoseBuildOrTestsImportTheChange`
- `internal/gatecli#TestScanGuards_AWholeScopeKeepsTheWatchedGuardTestsItsChangesLeaveAlone`
- `internal/gatecli#TestScanGuards_RunsTheRecordingTestsBesideTheGuardTests`

**Uses:**
- `internal/gatecli#verifyCard`
- `internal/gatecli#newStrayRepo`
- `internal/gatecli#strayRequest`
- `internal/gatecli#strayRun`
- `internal/gatecli#writeTierModule`
- `internal/gatecli#standaloneWorktree`

**Intent:** Make each narrow `internal/gatecli` `tier1` test a step of a kept flow, or fold it into one table, as D4 asks of a narrow `tier1` test whose rule no row of D2 holds.
Each keeps every check it makes today, and its own setup: a step that builds its own repository or hub builds it inside the step.
None of these tests carries a `//lym:only` marker, and each calls `t.Parallel`, so each joins a flow with no marker that calls `t.Parallel` too.

- **Steps of `TestGateTest_LiveFlowsOverOneHub`**, `tier1`, no marker, parallel:
  `TestGateTest_UnsetDirFollowsTheAnchor` and `TestGateRunner` over `scenarioConfig`;
  `TestGateCardVerify` over its worktree and `verifyCard`;
  `TestExitCodeOf`, `TestFailureReport_ReadsARealRepository`, `TestRunTierStrayFiles`, `TestRunInvocationsCoveredTierShares` and `TestBuildWorktree_AnswersWhetherTheWorktreeAsItStandsBuilds`,
  each over the repository or hub it builds today.
  `TestRunInvocationsCoveredTierShares`'s skip stays on its own step's `t`, so it skips no other step.
  The steps from `TestExitCodeOf` and `TestRunTierStrayFiles` each open with a `runtime.GOOS == "windows"` skip on the step's own `t`:
  their source files are `//go:build !windows`, since their commands run a POSIX shell, and `test_integration_test.go` has no build constraint.
  Each test becomes one `t.Run` step whose body is the test's body after its `tiergate.Require` and `t.Parallel` calls; its own subtests stay inside it.
- **A step of `TestGateTest_DetachedRun_FrontLifeCycle`**, `tier1`, no marker, parallel: `TestGateTest_DetachedRun_OutsideAHub`, over `standaloneWorktree` as today, as one `t.Run` step.
- **`TestCardPackageReach`**, `tier1`, in `carddependents_integration_test.go`, one table over the real `go list` reads of the four tests of that file:
  a row names its call (the card-dependents read, `importersOf` or `scanGuards`), its module and its wants, and holds every check of `TestCardDependents_…`, `TestImportersOf_…` and both `TestScanGuards_…`.
- The files left empty, `cardverify_integration_test.go`, `exitcode_integration_test.go`, `failurereport_integration_test.go`, `strayfiles_integration_test.go`,
  `testtargets_integration_test.go` and `worktreebuild_integration_test.go`, are removed with `git rm`.

Two narrow `tier1` tests stay as they are, `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` and `TestGate_ARefusedTenterStartRunsNothing`:
each sets process env with `t.Setenv`, which panics under a test that called `t.Parallel`, and every kept flow calls `t.Parallel`;
no row holds their rules, the build and tier directories against a checkout root and a refused tenter start that runs nothing, so neither goes.
The overview's `## Shared Decisions` records this departure from D4.

A moved test is one top-level test less and one `t.Run` more, so the steps keep the package's count;
the table makes four tests one test and its loop, so the count falls by two, and the top-level count by twelve.

**ImpactSummary:** Test-only; thirteen narrow tier1 tests become ten flow steps and one table over the same reads and checks.
