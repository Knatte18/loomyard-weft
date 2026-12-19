```yaml
lens: row-validity
outcome: reported
```

Row-validity lens review of the 15-card plan: whether each planned row reaches its branch and fails when the code is wrong, and whether each new test is admitted.

**Findings**

1. **MEDIUM — Card 6, the `TestCounters` rows taken from `TestVSTestCounterInvocationClosesAnOpenSummary`.** The card puts the `startInvocation` or `replaceInvocation` step "before the row's writes", so the moved rows never reach the branch where an open summary is closed.
   - In the source test, `startInvocation` runs first, then the write `Total tests: 9`, then the boundary step, then the write `Passed: 4` (`internal/gatecli/counters_test.go:113-122`).
   - The wants depend on that order: `{discovered: 9}` for a started invocation, and `{discovered: 1, passed: 1}` for a replaced one (`counters_test.go:103-108`).
   - With the step taken before both writes, the first row would count discovered 9 and passed 4. The row would then assert something other than what the source test pins.
   - Fix: the row's step runs between the opening line and the outcome line, as `boundary` does today. The card should name that field.

2. **MEDIUM — Card 6, deleting `TestRunTierEndsAVSTestSummaryWithItsInvocation`.** The card says the counter rows "assert the summary it pins", but they do not.
   - The deleted test drives `runTier` over two invocations, `cut.csproj` and `next.csproj`. It asserts discovered 1 and passed 0, which proves that `runTier` closes the counter's summary at the boundary between invocations (`internal/gatecli/tierrun_test.go:870-881`).
   - The counter rows call `startInvocation` and `replaceInvocation` on the counter directly. They would still pass if `runTier` stopped calling them between invocations.
   - Fix: keep the test, or name the kept test that runs two vstest invocations through `runTier`.

3. **MEDIUM — Card 11, deleting `TestRunTierNamesEnvThatDiffersFromTheSession`.** This test is the only one that pins how `runTier` wires the env line, and no kept test catches a break in that wiring.
   - It asserts that `runTier` writes the env-override line to stderr and to the run log, and that the session's value appears in neither (`internal/gatecli/tierrun_spawn_test.go`, lines 380+: its checks at relative lines 47-54).
   - That is the wiring at `internal/gatecli/tierrun.go:206`. `TestEnvOverrideLine_…` calls `envOverrideLine` alone (`tierrun.go:595`).
   - The session-value check guards against a leak, which counts as critical.
   - Fix: keep it, or fold it as a row into a kept `runTier` test such as `TestRunTierNoTestNotice`.

4. **MEDIUM — Card 11, cutting `TestGateLoadRefusal_NamesTheStepAndTheWayForward` to values Go fills.** Once the fixed phrases go, the rows no longer fail when the wrong branch is taken.
   - The branch of `gateLoadRefusal` is told apart only by its fixed text (`internal/gatecli/gateload.go:114-134`):
     - a hub config that is absent gives "the hub has no gate config … lym fabric reconcile";
     - a hub config that cannot be read gives "cannot read the hub's gate config … take the step it names";
     - the two worktree branches differ the same way.
   - Rows that check only `/x`, `boom`, `slots: below 1` and `RoleClause` would still pass if the switch picked the wrong step.
   - D5 moves the values Go fills to a row, but the choice of way forward per step is a decision, not static wording.
   - Fix: keep one distinguishing phrase per branch, such as the way-forward verb.

5. **LOW — Overview "test counts only fall" and Card 13.** Card 13 says reportengine's count "falls by eleven top-level tests", but the card's own targets give nine.
   - It deletes twelve top-level tests and creates three: `TestComputeCostBreakdowns`, `TestArchivedRecords` and `TestCompute_ReadsEachSourceOnce`.
   - The direction is still downward, so only the stated figure is wrong.

6. **LOW — Card 3, `TestDecideSharedType`.** It is a new top-level test over one two-field condition, `WholeAcrossProjects && Projects > 1`. Its three rows could be rows of `TestDecideTierShare` if one fact struct held both rules.
   - That saves one baseline raise. As planned, D2 admits the test only with the raise the card states.

**Checks that need no fix**
- Card 14's dropped arbiter row is valid: a spawn before the span and a spawn after it share one case (`internal/reportengine/timingwaits.go:412`).
- Card 10's new `TestFarmBar` row and widened want reach `peerCause` through `BarNoPeer`, and both fail if they are wrong (`internal/gatecli/farmpeer.go:113`). The alice refusal text matches `internal/gatecli/farmssh.go:148`.
- Card 12's `fullRun` rewrite through `taggedRun` keeps `fullRun`'s batten snapshots keyed by slug (`internal/reportengine/fake_test.go:410-417`), and `wakeRun` builds through `fullRun` (`internal/reportengine/wakes_test.go:63`).

**Calls made**
1. Grepped `internal/gatecli` for "logs in as", the `keyName` body, `counters_test.go:93-133` and `tierrun_test.go:862-886`. My context had neither the refusal wording for another user nor the bodies of the VSTest tests.
2. Read `internal/reportengine/fake_test.go:405-425`, `timing_test.go:60-90` and `timing_test.go:1395-1436`, to compare the builders Card 12 merges and the timing rows Card 14 drops.
3. Grepped the `gateLoadRefusal` body, the `envOverrideLine` callers and the asserts of `tierrun_spawn_test.go:380-437`, to judge Card 11's two cuts.
4. Read the `wakeRun` definition, how `wantFindings` matches, and the source of the "absent" strings, for Card 13's `fullRun` claim and Card 14's branch claim.
5. Read `internal/reportengine/timingwaits.go:400-425`, to confirm that the before-span and after-span cases share one branch.
