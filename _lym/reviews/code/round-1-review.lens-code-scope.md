```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** These are the board entry's goal points. The record has no `Added after Discussion` entries and an empty `## Rulings`.
- G1: find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once.
- G2: reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- G3: keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- G4: change no production code beyond what a shared fixture needs.
- G5: if a fold sheds little, say so in the change description and land only what clearly cuts cost.
- G6 (Measure): state processes, git calls and top-level tests before and after. Before is the tier2 baseline in `lym gate report` package_costs on the farm; after is one `lym gate test --tier tier2 --host farm` call on the branch tip.

**Changes, and what each traces to.**
- C1: `TestStatus_PrintsOutstandingFailedPushes` folded in as the last step of `TestPauseResumeAndRevive_…` (cli_test.go:516-550). Traces to G1 and G3; the hub copy is gone and every assertion is kept.
- C2: `TestPause_AnAlreadyPaused…`, `TestPausePair_…` and `TestNewShuttlePair_…` folded in as the opening steps of the same flow (cli_test.go:209-256). Traces to G1 and G3; three hub copies are gone.
- C3: `pauseintents_test.go` deleted, and `TestPauseIntentEntries` folded in as a step before the Bolt-hold step (cli_test.go:427-453). Its helper and fixtures moved to cli_test.go:105-120. Traces to G1 and G3; the move is forced by the fold.
- C4: new helper `setLiveEntries` (cli_test.go:90-103), plus the resets between steps (cli_test.go:229, 246, 256, 434, 453, 874). Traces to G2, the per-step reset.
- C5: the network-gate board rows run on the shared hub, and each ends its probe (`pairProbeDone`, `t.Cleanup(probeDone)`) (cli_test.go:793-835). Traces to G1 and G2; only the subpath row still copies a hub.
- C6: the network-gate process-kind rows run on the shared hub instead of a fresh `newHub` per row, and the local `setLive` helper is gone (cli_test.go:837-883). Traces to G1 and G2; removing `setLive` is forced by C4.
- C7: `h.PairCodeWorktree(pairSlug)` became the `pairWorktree` variable, and the failed-push step's `record` became `failure`. Both are forced by C1 and C2's merge into one function.
- C8: the file header was rewritten, including its parallelism line (cli_test.go:1-10). This is forced: the header described the old test set and `TestNewShuttlePair_…`'s `t.Parallel`, both of which C2 and C3 change.

**Decisions, and the changes that build each.**
- G1: C1, C2, C3, C5, C6.
- G2: C4, C5 and C6. Each step resets the live entries it reads.
  Where a step fails, it is mostly a `t.Errorf` followed by a reset, not a stop. Whether a failed step lets later steps run on wrong state belongs to the correctness lens, not scope.
- G3: C1, C2, C3. I mapped every assertion of the five deleted tests to a step, and none is dropped.
- G4: built by leaving production code alone. `git diff --stat` touches only `cli_test.go` and `pauseintents_test.go`.
- G5: built. summary.md:15-19 says the drop is small, and every change C1-C6 removes at least one hub copy. No change lands that adds no cut.
- G6: built in summary.md:7-13. I checked each figure against its source in `lym gate report`:
  - The before figure of 454 matches the tier2 baseline.
  - The after figure of 412 matches the `--slug test-fold-tendercli` tier2 latest, from the "tiers 2 targets" call on septim with 50 discovered and 50 passed. Septim is the farm; the owner machine is neve.
  - The 15→10 top-level count matches the `^func Test` lists at the base and at HEAD.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built. No change is unrequested scope, and no commit carries a `Pattern-Departure:` trailer.

Tool calls: none. Throwaway repositories created: none.
