```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F2 change set (the HEAD assertion in `codetipsettle_integration_test.go` and commit `ad0f12705`'s trailers) for agreement with its surroundings.

1. **LOW** — the test's doc comment (`codetipsettle_integration_test.go:21-24`) was not updated.
   - It says each read "refuses naming the refspecs to restore, and leaves the tracking refs where they were."
   - The new assertion at lines 77-79 also checks that the records store's HEAD stays at `before`, which the comment doesn't mention.
   - The test now checks something its contract text omits. The comment should say it leaves the tracking refs and the records branch HEAD where they were.

2. **LOW** — the `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails` trailer cites 34 lines, but the deletion hunk removes 37.
   - The count of 37 comes from `git show ca66b0138` over `pull_integration_test.go`: it is the `-` lines of the hunk starting `@@ -702`. That hunk also removes one unrelated doc line.
   - "34" appears to be the hunk's net change (`-43 +9`), not the removal.
   - The trailer's own wording says "in the hunk", which is accurate. The measured cause for the test itself is not exact, so the figure is loose.

3. No finding on the other trailers.
   - The removals they name match the review's three items: the pull refusal's `WeftPulled` false, the marker-change subtest's unchanged heads, and the seed-restore row.
   - The records-HEAD check the review also lists is now asserted by the new code, so it correctly has no trailer.
   - The marker-change count of 48 matches my earlier `-` count over that range.

4. No finding on the sibling test `TestRunRecordVerbs_RefuseAnUnsuppliedSeam`. It already asserts heads and refs in its own style, so the new check doesn't disagree with it.

Calls made:
- `git show ca66b0138 -- internal/fabricengine/pull_integration_test.go | … grep -c '^-'`: to count the removed lines in the pull-refusal hunk, which the context showed only partly.
