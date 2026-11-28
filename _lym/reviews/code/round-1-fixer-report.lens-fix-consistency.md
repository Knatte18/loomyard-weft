```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set.

1. **LOW**: `queue.go` `OutcomeFailed` doc, left unchanged by the new `keepOutOfBatches`.
   - **Issue:** `internal/landingqueue/queue.go:38` still says "OutcomeFailed means the gate failed on the run's work."
   - **Evidence:** `judgeFixerChange` now sets that outcome before a fix review of an over-cap change, on a path where the gate passed (`case passed && (rec.FixReview == "" || spent): return fz.judgeFixerChange`).
   - **Same staleness:** the rewritten `Entry.Commit` doc names only "the task head of a run whose own fixer took it", not a fix review.

2. **LOW**: `originreconcile.go`, the sentence added to the `ReconcileOrigin` doc.
   - **Issue:** It was inserted between "A judge-only scope stops there." and "Any other scope then moves each branch behind origin.", so "Any other scope" now follows a sentence about detached pairs and loses its referent.
   - **Twin left stale:** the `originTargets` doc ("lists the branches of the scope that have an origin tracking ref") does not mention that a marked detached worktree is now listed under the marker's branch, while an unmarked detached one is skipped along with its records branch.
   - **Twin left stale:** the `DropLocal` doc, which enumerates what it gates and moves, does not mention that a detached pair is skipped. Only an inline comment says so.

3. **LOW**: `contracts/orchrole/role-landing-halts.md`, "after which the board task is marked done and main is pushed".
   - **Issue:** The order is reversed.
   - **Evidence:** the `finalize.go` `pushParent` doc says "It writes no board `done`, since that write is made once origin holds the landing."

4. **LOW**: `finalize_queue_integration_test.go`, new `githubOrigin` helper and `deps.IsTestFile = planparser.IsAnyLanguageTestFile`.
   - **Issue:** The file header still says "Each row replaces only the gate command and the two agent session seams, and provokes failures through state." The change set adds a further row that replaces `PullRequest.Origin` with a hand-written closure (`AMemberGitHubsRulesSendThroughAPullRequest`) and one that replaces `IsTestFile`.
   - **Twin of F2:** F2's rule (`PATTERN-test-stand-ins`: no function in a seam field standing in for another module) was applied to `Mode`, `LandBlockers` and `ParentOwner`. `Origin`, which loomcli's wiring answers in production, is still hand-written and now centralised in that helper.

5. **LOW**: `pattern/PATTERN-landing.md`, "Alone" bullet.
   - **Issue:** It still lists only "A pull-request landing, a batch of one, and a run with outcome `failed` or `conflict`".
   - **Evidence:** the lines added to the "Batch" bullet make a run whose current entry holds a fixer change a further case that lands alone.

Tool calls (1 of 6):
- One grep over `contracts`, `docs`, `pattern`, `internal/heddleengine`, `internal/landingqueue` and `originreconcile.go` for stale twin wording, plus `cat internal/landingqueue/doc.go`; my context lacked the recipe comments and the package doc. No further finding came from it.
