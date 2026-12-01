```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, which checks that the fix covered every member of the sets behind F1 and F2.

**Findings left unchecked:** none.

1. **MEDIUM: one offline test in F1's set is still serial.**
   - **Changed text:** the `t.Parallel` additions in commit `aad2a157e`; the new bullet in `_lym/landing/summary.md` ("The package's other offline tests that ran serially and touch no process-wide state now call `t.Parallel` too"); and the "What stays serial" bullet ("Each of these says in a comment what it touches").
   - **What is wrong:** `TestStepRunsNote_StopsTheStepsRunsAndNamesTheRest` (`internal/loomcli/looparm_test.go:110`, tier0) has no `t.Parallel()` and no comment naming any process state.
   - **Evidence:** its body uses only local slices, closures and literal `"/steps"` strings. It has no `t.Setenv`, `t.Chdir`, `logcapture` or package-variable write. The fixer's own list of serial tier0 tests included it (`looparm_test.go:110-179`), but no edit was made to `looparm_test.go`.
   - **Effect:** the new summary bullet is false, and the test breaks `PATTERN-test-speed`'s rule that a test calls `t.Parallel` unless it touches process-global state.
   - **Fix:** add `t.Parallel()` after its `tiergate.Require(t, 0)`.

**Rest of F1's set:** every other top-level test still without `t.Parallel` uses `t.Setenv` (directly or through a helper), the `cobra` global or `logcapture`, and has a comment saying so. For the two `MarkTaskDone` tests that comment is at the top of the file. No test calls `t.Parallel` twice at top level.

**F2's set:** the `git show 547298fb5` output already in context gives twelve tmux-tier tests plus the repository-scan guard, which matches the new summary text and the new commit message.

Tool calls:
1. An `awk` scan of `internal/loomcli/*_test.go` for top-level tests whose top-level `t.Parallel` count is not one. My context only had the list from before the edits.
