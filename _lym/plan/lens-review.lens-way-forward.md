```yaml
lens: way-forward
outcome: reported
```

Plan review through the way-forward lens: each refusal, stop or recovery step the cards add, and whether the next step it names can succeed.

**Findings**

1. **MEDIUM — cards 10, 17 and 22, step 1 and step 5: the redundancy run sees no `tier1` test, so the proof run proves nothing for `tier1` tests.**
   - The command the cards prescribe is `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package>`.
   - `tierSelection` drops every tag that does not start with `tier`. With none left, it selects tier 0 (`cmd/testtiming/main.go:220-231`). The run therefore sets `LYM_TEST_TIER=0`.
   - `tiergate.Require` skips any test outside the selection (`internal/testkit/tiergate/tiergate.go:63`). A skipped test is not judged (`internal/testcover/doc.go:25`); it goes under "No coverage" as skipped (`internal/testcover/verdict.go:111-112`).
   - Card 17 consequences:
     - No battencli flow test (`tiergate.Require(t, 1)`, e.g. `beamflow_integration_test.go:107`) can ever be listed as removable.
     - A `tier0` test whose only other holder is a `tier1` flow shows as uncovered, and card 17's step 2 keeps it.
     - Card 17's step 5 ("the report run after the cut is the proof") cannot show that a `tier1` deletion, or a deletion card 16 made, left its rule held.
   - Card 22: the same holds for `seamchild_linux_test.go`, which uses `tiergate.Require(t, 1)`.
   - The obvious way forward has its own refusal. Tags that select tiers 0 and 1 (e.g. `tier0,tier1`) differ from the existing report's header, which reads "under the tags `integration,tmux`" (`docs/benchmarks/test-redundancy.md:3`). A run with tags that differ from the header "refuses and writes nothing" (`cmd/testtiming/main.go:70`), so it needs `-out` to a fresh file.
   - No card states either fact. The command comes from the decision record's added entry, so changing the tags is a `decision` for the parent to record.

2. **LOW — cards 10, 17 and 22, step 1: the report run rewrites a tracked file that no card lists.**
   - With no `-out`, the run splices the package's section into `docs/benchmarks/test-redundancy.md`, the default path from the exploration, which is a tracked file (it exists, header at `:3`).
   - Each cut card runs it twice (steps 1 and 5) but lists no `docs/benchmarks/test-redundancy.md` target.
   - So the commit either carries an unlisted change or leaves the tree dirty for the next card's gate.
   - Way forward: list the file on each cut card, or name `-out` under `.scratch/`.

3. **LOW — cards 10, 17 and 22, step 2 ("Delete each listed test, or each subtest"): the report never lists subtests.**
   - The runner runs each top-level test alone and the table rows are top-level tests (`cmd/testtiming/redundancy.go:137-139`; the runner parses only `--- PASS|FAIL|SKIP` lines, `internal/testcover/runner.go:91`).
   - A subtest the coder deletes has no report row behind it, and step 5's re-run cannot show it was not the only holder of a rule.
   - The cards need to name what backs a subtest deletion, or limit step 2 to the tests the report lists.

4. **MEDIUM — card 16, readopt restore step: dropping the branch lines drops the way forward of a kept refusal.**
   - The kept restore refusal's error carries `branch <records> <tag>` and `branch <task> <parent>`. These are the restore commands the refusal hands the operator.
   - The flow's next step performs exactly those commands by hand ("after the manual `git branch` restore, `ownerPreflight` re-adopts the pair").
   - Card 16 drops those assertions and keeps only `lym batten run <slug>`. D6 and `PATTERN-refusal-way-forward` require a kept test that reaches a refusal to assert its message, way forward included.
   - The unit rows of `TestOwnerPreflight_GoneTaskWorktree` build the tag name by hand. Only the flow proves that the real archive tag name in the message is one the next step can restore from.
   - Fix: keep the two branch-line assertions in the flow.

5. **LOW — card 11, `catchUpRefusalOf` registration kind: the planned way-forward row asserts its own input.**
   - Today that refusal's text is `"batten run: " + err.Error()` (`internal/battencli/catchup.go:190-191`). Its way forward is whatever the `boardengine.RegistrationError` text says.
   - In the planned signature `catchUpRefusalOf(kind, slug, cause string)`, the row supplies `cause` as a literal, so "asserting its way forward" checks the row's own literal, not a way forward battencli words.
   - The card should say the registration row asserts only the `batten run: ` prefix with the cause passed through.

**Checked and found sound**

| Card | Refusal or stop | Next step | Progresses |
|---|---|---|---|
| 6 | `FreshLockWait` runs out | `ErrDobbyRunning`, unchanged | yes |
| 9, step 2 | Re-exec refused | Notice naming `lym beam start` | yes |
| 13 | Each moved refusal (pause cover, pre-drive, continue pass, pre-step kinds) | Texts stay in the methods | yes |
| 14 | Each wiring case | Asserts message and way forward | yes |
| 16 | Teardown phases | Kept rerun/retry text | yes |
| 19 | Stuck verdicts | Next `Call` retries | yes |
| 21 | Stuck cases | Assert reason and way forward | yes |

**Tool calls**
- Grepped `cmd/testtiming` for tag and header handling and read the report's header: my context lacked how `-tags integration,tmux` is treated.
- Read `cmd/testtiming/main.go:200-269`: needed `tierSelection`'s rule for tags that name no tier.
- Grepped the battencli/battenshed file heads, `redundancy.go` and `tiergate`: needed whether `tier1` tests skip under `LYM_TEST_TIER=0`.
- Grepped `internal/testcover` for skip handling: needed whether a skipped test is judged.
- Read `internal/battencli/catchup.go:28-199`: needed the current refusal texts to judge card 11's way-forward claim.
