# Card 4 — cli-target-tables

**Create:**
- `plan:internal/gatecli#TestCallRefusals` -> `func TestCallRefusals(t *testing.T)`

**Delete:**
- `internal/gatecli#TestTmuxTierRefusal`
- `internal/gatecli#TestRefusesRunAgentCall`
- `internal/gatecli#TestCappedCall_LeavesAnUnrefusedTmuxTierCallToTheInProcessRun`
- `internal/gatecli#TestGateTest_RefusesBeforeResolvingTheHub`

**Move:**
- `internal/gatecli#TestRenderTargetList`
- `internal/gatecli#TestTargetsIn`
- `internal/gatecli#TestMarkedScope_TakesATargetFromTheWorktreeRoot`

**Uses:**
- `internal/gatecli#tmuxTierRefusal`
- `internal/gatecli#RefusesRunAgentCall`
- `internal/gatecli#cappedCall`
- `internal/gatecli#Command`

**Intent:** Fold the `tier0` CLI refusal tests into one table and the target tests into one file (D4).

- **CLI refusals.** `TestCallRefusals`, `tier0`, in `cli_test.go`, takes every row of the four tests of `cli_test.go`.
  A row names its call and its input:
  - a parsed request, calling `tmuxTierRefusal(cfg, request)` and wanting the refusal text or none, as `TestTmuxTierRefusal`'s rows do;
  - a call's words, calling `RefusesRunAgentCall(cfg, words)` and wanting the bool, as `TestRefusesRunAgentCall`'s rows do;
  - a capped call, calling `cappedCall` with the fake `detachSeams` and wanting the bool, as `TestCappedCall_…`'s rows do;
  - command-line args, running `Command()` through `clihelp.ExecuteIn` in an empty temp dir and wanting exit 1, the refusal substring and "way forward",
    as `TestGateTest_RefusesBeforeResolvingTheHub`'s rows do.
  The table has one loop.
  The capped rows set process env with `t.Setenv`, so the top-level test and those rows run without `t.Parallel`; every other row calls `t.Parallel`.
  Every row of the four tests is kept, with its want.
- **Targets.** `TestRenderTargetList` and the two tests of `targetpath_test.go` move into `testtargets_test.go`, unchanged, beside the other target tests D4 puts there;
  `targetlist_test.go` and `targetpath_test.go`, then empty, are removed with `git rm`.

The table adds under 0.01 s to one `tier0` run beyond the rows it takes.
The package's test count falls by six: four tests and their four loops become one test and one loop.

**ImpactSummary:** Test-only; four tier0 refusal tests become one table, three tests change file and two test files go.
