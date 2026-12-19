# Card 11 — reedengine-redundancy-cut

**Edit:**
- `internal/reedengine#`

**After:**
- `1-reedengine-verb-family-call-tests`
- `2-reedengine-shell-window-fix-table`
- `3-reedengine-strands-window-table`
- `4-reedengine-recorded-session-stages`
- `5-reedengine-pure-rule-rows`
- `7-reedengine-strand-lifecycle-flow`
- `8-reedengine-windows-layout-flow`
- `9-reedengine-attached-client-flow`
- `10-reedengine-server-flow`

**Intent:**
The one deletion card of reedengine, by the redundancy report (the record's added-after-Discussion decision).
It deletes narrow tier0 tests and unused helpers, and folds the other tier0 tests of no admitted kind into card 1's family tests;
no production code changes.

1. Run the report over the package as the overview's `## Shared Decisions` gives the command:
   `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/reedengine -out .scratch/test-redundancy-test-cut-reed.md`.
   The report file is not committed.
   Its evidence is the run's stderr line `redundancy: internal/reedengine (<n> tests)` and the report's candidate list for the package.
   When the session refuses the run, ask the parent to run it and take the stderr line and candidate list from its answer.
2. Delete each test this first run lists as removable, and no other report candidate, whose rule a kept table row or flow subtest holds (D7),
   read before deleting it: a tier0 `fakeTmux` test that re-checks a pure rule a table holds,
   a test of `agentname`'s naming or `shell`'s quoting rules, and a test that pins only error wording.
   A test the report lists that pins a rule no kept row or flow holds is not deleted here; step 4 says whether it moves.
   A test carrying `//testtiming:keep` is deleted only when its replacement row or subtest asserts what the marker's reason names (D7).
3. Keep, whatever the report says: D5's per-verb-family tests (card 1), the D2 tables (cards 2 to 5),
   the existing tier0 tables of pure functions the acceptance criteria name, such as `TestPlanReconcile`, `TestPlanOwnWindowPlacement`, `TestPlanResumeLaunches_ThreeLifecycleStates` and `TestClassifyIfAbsent`,
   the source-scanning tests `panebin_enforcement_test.go` and `selvagepane_enforcement_test.go` (D7),
   and the contract tests `TestMultiplexerContract`, `TestExactSessionTargetsNeverPrefixMatchSiblings`, `TestSessionNameRewriteIsSilentAndExactTargetsMissIt` and `TestDisplayMessageDoesNotErrorForAnAbsentSession`.
   A test is a table of a pure function when every function it tests reads and writes no file, process, environment variable, clock, lock or log,
   makes no tmux call, and takes values the test builds; a test of one case is a table of one row.
4. Delete, whatever the report says, every test of `agentname`'s naming or `shell`'s quoting rules, whether or not it drives a fake (D7).
   Then delete or fold every other tier0 test that step 3 does not keep, whether or not it drives a fake, again whatever the report says.
   Find them by reading every `^func Test` of every `internal/reedengine/*_test.go` except the `_integration_test.go` files;
   the files with a build constraint and those of package `reedengine_test` count too. `TestMain` is no test.
   For each such test:
   - Delete it when a D2 table row, a kept table of a pure function or a kept flow subtest holds its rule,
     or when it pins only error wording (D5, D7).
     `TestClockTicksFromAuxvReadsHostVector` is one: the `DeclaredRate` row of `TestClockTicksFromAuxv` holds reed's rule,
     that the entry under key 17 is read as the clock tick rate.
     Its check that this host's own vector holds such an entry is dropped, a fact about the kernel and not a rule of reed's;
     it cannot move, since the `unix` package does not build on Windows and the family file carries no build constraint.
     The commit message records the drop as a `Loosened-Check:` trailer naming that cause.
   - Otherwise move it, as a subtest that keeps its assertions, into the card 1 family test of the verb it drives
     or of the verbs that call the function it tests (D5, and the overview's family map).
     One that no single family's verbs call goes to family 4.
     A family test that takes in a test capturing the process-wide logger or setting process-global state drops `t.Parallel`
     and names that state in its doc comment (D5).
     A subtest from a file with a build constraint skips on the platforms the constraint left out, read from `runtime.GOOS`,
     since the family file carries no build constraint.
     A subtest from a `reedengine_test` file drops the `reedengine.` qualifier.
     A moved test keeps the answers it scripts today and gains none.
     Before the commit, break the code each moved subtest covers, see the subtest fail, and restore the code;
     the commit message names each subtest that skips on this host and so was not seen to fail.
   A helper a moved subtest needs moves with it, unless a kept test in another file uses it too.
5. Trim the subtests of card 1's `TestWindowVerbs_TmuxCalls` that repeat a table: the report judges whole top-level tests and never flags a subtest.
   The shell-window subtest keeps one case per call shape (rename, move, both, none, failed repair opening the episode, repair closing it)
   and drops the cases whose outcome only card 2's `planShellEpisode` and `planShellWindowFix` rows decide.
   The geometry subtest drops the rows card 5's `TestPinArgvs` holds, the empty shell path's missing pins and the `default-command` value,
   and keeps `AllOptionsIssued`'s ordered call list.
6. Delete every helper and fixture nothing uses after the deletions, `fakeTmux` helpers included (D7),
   and every test file the deletions and moves leave with no test function.
   `testmain_test.go`, whose `TestMain` stays, and a support file that a kept test still uses stay.
7. Run the report again.
   Every report-driven deletion of step 2 is checked against the first run's `Removable` set; one that was not in it is restored.
   A test newly listed under no coverage carries the reason from its own run: read it, and fix or restore a test listed as `failed`.
   The `Removable` set is what the tool judges deletable together with every other test kept (`cmd/testtiming/redundancy.go`, `verdict.removable`),
   so it vouches for step 2 alone.
   What shows that no rule lost its last holder is the read of each deleted test against the kept row or subtest that holds its rule.
   The commit message lists the deleted and moved tests, names that row or subtest beside each deletion outside the `Removable` set,
   and quotes both runs' stderr lines and the removable set.

`go vet ./internal/reedengine` passes after the deletions.
`internal/reedengine/doc.go` and the comment in `generation.go` name only `contract_integration_test.go`'s kept tests and the two enforcement files, which stay.
A grep of every kept `.go` file of the package, test files included, for each deleted or moved test name
and each test file name this card or an earlier one deletes finds nothing, or the citing comment or string is corrected in this card.
One such string is the `relative value` row of `TestValidateToldWorktreeRootLive`, which names `server_test.go` as a file that exists;
it names the file the test moves into.

**ImpactSummary:** test-only deletions and folds across reedengine's tier0 test files; no production code or exported surface changes.

**Commit:** 11: reedengine: delete or fold the narrow tier0 tests
