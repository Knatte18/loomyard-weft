```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Findings whose set I left unchecked: none. F3's dropped-step search covered test and subtest names only, not single assertions inside a step.

1. **MEDIUM**, `_lym/landing/summary.md`, `## Removed tests`, the new bullet "`WorktreeChangedFiles` on a clean checkout". Its reason is false: "The empty list is git printing nothing, and the dirty checkout reads that output through the same code."
   `internal/gitrepo/worktree.go:23-35` runs no git. It takes `r.worktreeStatus()`, a go-git `Status()` in process, and keeps the entries that are not `git.Unmodified`. The honest reason is that the dirty read filters unchanged entries through the same loop, or the text should give no such reason.

2. **LOW**, `_lym/landing/summary.md`, `## Figures for internal/gitrepo`, "Test lines | 9,301 | 6,632". The F1, F2 and F5 commits added 17 test lines, so the figure is now 6,649.
   `cat internal/gitrepo/*_test.go | wc -l` gives 6649, and `git diff --numstat b45256a69 HEAD` sums to +17 in test files.

3. **LOW**, `_lym/landing/summary.md`, the dropped-steps list that F3(3) asked to complete. Two removed `TestGoGit_StandaloneRepo` steps with no replacement are still missing:
   - "successful open is cached", which asserted that two `goGit()` calls return the same handle.
   - "repeated reads of an absent sha reindex nothing". The list's "These guard speed" bullet names only the walk bound and the shared decoded index.

The other sets hold:
- **F5:** no other changed `.go` file has a file comment flush against `package`, apart from `doc.go`, which is the package doc.
- **F4:** I found no other comment in `internal` or `cmd` that still describes the deleted recovery.

Throwaway repositories: none created.

Tool calls:
1. Scanned the changed `.go` files for comments flush against `package`; my context showed only the seven named files.
2. Grepped for terms of the deleted recovery and counters; my context had no repo-wide search.
3. Listed removed test and subtest names from the diff; my context showed only the `gogit_test.go` diff.
4. Read the old `worktree_test.go` and the new refusal table; my context had only grep hits.
5. Counted test lines, ran numstat and read `WorktreeChangedFiles`; my context had none of these.
