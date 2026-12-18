```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of this round's four fix commits.

**Sets left unchecked**
- F2: only the review's six items and part of the other dropped assertions were searched. I did not rerun the search over every assertion the range removed.
- F4: I searched the comment lines added in non-test `loomcli` and `loomcore` files. I did not search comments in test files or other packages.

**Findings**

1. **MEDIUM**: `internal/loomcli/wiringfamily_pairbudget_test.go`, file header line 3.
   - The header still says "They run in order on the pair hub copy the test hands them."
   - The restored `wiringRiskBudgetFollowsTheChange` in that file takes its own copy through `wiringPairHub(t)`, as its own doc comment says.

2. **LOW**: `internal/loomcli/wiringfamily_pairhub_test.go`, the doc comment of `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` (lines 68-73) and the file header.
   - The comment says "The steps run in order on one copy" and names only the owner-verdict step as taking a hub of its own.
   - `RiskBudgetFollowsTheTaskChange` now takes its own copy too.
   - The comment's step order also leaves out the new `PairSlugOfAnswersThePairAndNotThePrime` step, which runs first, ahead of the arm step the comment says reads first. The file header's list of covered seams omits the pair slug.

3. **LOW**: `internal/loomcli/readsfamily_beamhub_test.go`, the doc comment of `TestReadsFamily_OverTheBeamHub`.
   - The file header gained "receivers", but the function's doc comment describes only the orch chain, the record commit and the parent refusal.
   - It does not mention the new `liveStrands` assertions on which runs a project record and a task record reach.

4. **LOW**: F2's set is wider than the review's six items.
   - The range's old `wiringRiskBudgetReachesEveryReader` also asserted that `perchHardCap` over a high-risk change returns 2 with the route `lym config profiles --set wide.darn.loom.code.hard_max_bounces=&lt;n&gt;`. That assertion is still gone.
   - `loomcore`'s `TestRiskHardCapRaise` pins only the text. The restored test discards `hardCapRaise` (`got, _, err := withHubRiskBudget`), and no `perchHardCap` row in `circling_test.go` expects a `lym config profiles` route.
   - So nothing checks that the risk level's raise route reaches the circling reader, and no `Loosened-Check:` trailer records the drop.

The study's preamble, its index entry and the other two documents that cite the study showed no stale claim in my search.

**Tool calls**
- Grep of `internal/**/*_test.go` for other dropped assertions: my context did not show which tests elsewhere hold them.
- `git diff` of added comment lines in non-test `loomcli` files: the context showed only the two comments F4 named.
- Grep of `docs` for the study's name and stale phrases: the context showed only the report and its index line.
- `git diff` of added comment lines in `loomcore`, plus a grep of the pair-hub test's doc comment: the context did not show the `loomcore` files, and the grep confirmed the comment's current text.

No throwaway repositories were created.
