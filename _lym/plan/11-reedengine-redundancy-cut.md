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
It deletes narrow tier0 tests and unused helpers only; no production code changes.

1. Run the report over the package as the overview's `## Shared Decisions` gives the command:
   `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/reedengine -out .scratch/test-redundancy-test-cut-reed.md`.
   The report file is not committed.
   Its evidence is the run's stderr line `redundancy: internal/reedengine (<n> tests)` and the report's candidate list for the package.
   When the session refuses the run, ask the parent to run it and take the stderr line and candidate list from its answer.
2. Delete each test this first run lists as removable, and no other report candidate, whose rule a kept table row or flow subtest holds (D7),
   read before deleting it: a tier0 `fakeTmux` test that re-checks a pure rule a table holds,
   a test of `agentname`'s naming or `shell`'s quoting rules, and a test that pins only error wording.
   A test the report lists that pins a rule no kept row or flow holds stays.
   A test carrying `//testtiming:keep` is deleted only when its replacement row or subtest asserts what the marker's reason names (D7).
3. Keep, whatever the report says: D5's per-verb-family tests (card 1), the D2 tables (cards 2 to 5),
   the existing tier0 tables of pure functions the acceptance criteria name, such as `TestPlanReconcile`, `TestPlanOwnWindowPlacement`, `TestPlanResumeLaunches_ThreeLifecycleStates` and `TestClassifyIfAbsent`,
   the source-scanning tests `panebin_enforcement_test.go` and `selvagepane_enforcement_test.go` (D7),
   and the contract tests `TestMultiplexerContract`, `TestExactSessionTargetsNeverPrefixMatchSiblings`, `TestSessionNameRewriteIsSilentAndExactTargetsMissIt` and `TestDisplayMessageDoesNotErrorForAnAbsentSession`.
4. Trim the subtests of card 1's `TestWindowVerbs_TmuxCalls` that repeat a table: the report judges whole top-level tests and never flags a subtest.
   The shell-window subtest keeps one case per call shape (rename, move, both, none, failed repair opening the episode, repair closing it)
   and drops the cases whose outcome only card 2's `planShellEpisode` and `planShellWindowFix` rows decide.
   The geometry subtest drops the rows card 5's `TestPinArgvs` holds, the empty shell path's missing pins and the `default-command` value,
   and keeps `AllOptionsIssued`'s ordered call list.
5. Delete every helper and fixture nothing uses after the deletions, `fakeTmux` helpers included (D7), and every test file left with no test function.
6. Run the report again.
   Every report-driven deletion of step 2 is checked against the first run's `Removable` set; one that was not in it is restored.
   A test the second run lists under no coverage that the first run did not is a sign a deletion took a block's last holder: the deletion that did is restored.
   The commit message lists the deleted tests and quotes both runs' stderr lines and the removable set they deleted from,
   which is the proof that no deleted test was the only holder of a rule.

`go vet ./internal/reedengine` passes after the deletions.
`internal/reedengine/doc.go` and the comment in `generation.go` name only `contract_integration_test.go`'s kept tests and the two enforcement files, which stay;
a grep of the package's non-test files for each deleted test name finds nothing, or the citing comment is corrected in this card.

**ImpactSummary:** test-only deletions across reedengine's tier0 test files, chosen by the redundancy report; no production code or exported surface changes.

**Commit:** 11: reedengine: delete the narrow tests a kept row or flow covers
