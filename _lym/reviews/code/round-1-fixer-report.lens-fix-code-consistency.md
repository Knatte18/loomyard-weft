```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix agrees with its surroundings and covers each set the findings are about.

**Sets left unchecked:** F7, the removed checks that are in no trailer. I did not compare the deleted tests with the trailers and the "No longer checked" list, so the four added items are taken from the review.

**Findings**

- **LOW:** `_lym/landing/summary.md`, the paragraph under "Removed tests'" preceding section "The flows", is stale after the F1 fix.
  - It says `TestInvalidRevisionsAreRefusedBeforeGitRuns` now also holds the writes' refusals, and that "Of those, `MergeFFOnly`, `MergeTreeStages` and a parent of `WriteCommitTree` had no such test before."
  - The F1 rows added refusal tests that did not exist before: `DeleteRemoteTagsLeased` with an invalid or empty lease, and `DeleteRemoteBranchLeased` with an empty lease. The review's F1 says "The base had neither case".
  - The sentence should name these too.

No findings on the other sets:
- **F8:** in the `internal/gitrepo` files this branch added or changed, the only functions without a doc comment are `TestLocalWrites`, `TestPushAndFetch` and `TestRemoteRefsLock`.
- **F3 and F4:** the blocking holds in the flows are the round lock in `pushRounds` and `startUnderHeldLock`, and both now release on failure. The other hold, in `remoterefsgate_integration_test.go`, belongs to a moved test that this fix did not touch.
- **F5:** `awaitLanded` has one call site, and it uses the method form.

Tool calls (2 of 6), no throwaway repositories created:
- An `awk` scan of the branch's changed `internal/gitrepo` files for functions without a comment above them, because my context does not hold all of those files.
- A `git grep` for lock holds and `awaitLanded` in `internal/gitrepo` tests, because my context does not show the other test files.
