```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

**Sets I left unchecked**
- F4: I did not search for other test helpers that read every `*gitexec.GitError` as "absent".
- F5/F6: I did not re-derive the summary's figures or subcommand counts from the census.
- F8: I did not re-search the write sequences.

**Findings**

1. **MEDIUM**: `internal/gitrepo/inprocess.go`, `commitOf` (the F11 twin).
   - The F11 fix guards only `forEachRefInProcess` and `refTipsInProcess`. `reflogFile` already excluded `perWorktreeRefPrefixes`, but `commitOf` accepts any plain `refs/` name, per-worktree ones included.
   - go-git's `mapToRepositoryFsByPath` (`repository_filesystem.go:34-50`) sends only the directories `refs/bisect`, `refs/worktree` and `refs/rewritten` to the worktree's git dir. A file under them, such as `refs/bisect/bad`, has first element `refs` and is read from the common dir.
   - So in a linked worktree, `VerifyCommit`, `HasCommit` and `IsAncestor` on such a name can answer from the main worktree's ref, where git reads the linked worktree's own.
   - A guard with `hasAnyPrefix(name, perWorktreeRefPrefixes)` returning `errAskGit` would cover it. I did not reproduce this against git.

2. **LOW**: `internal/gitrepo/push.go`, the `HasUnpushed` and `HasUnpulled` doc comments.
   - They still say a HEAD or upstream within a few hundred commits "is answered in process".
   - The fix added cases that go to git: a replace ref or grafts file, and an upstream no fetch refspec maps. It updated `IsAncestor`'s doc for the first of these, but not these two.

3. **LOW**: `internal/gitrepo/refscan.go`, the `ForEachRef` and `BranchCheckouts` doc comments.
   - The fix extended both lists of when git answers, but left out the new F3 condition, an environment that redirects what git reads (`GIT_INDEX_FILE` and the rest).
   - `doc.go` and the change description both state it.

4. **LOW**: `_lym/landing/summary.md`, the subcommand table's `rev-list` row.
   - It says "read, kept".
   - The same file says `HasUnpushed` and `HasUnpulled` now walk in process, and those were `rev-list --count` calls, so the row should say "partly moved".

No throwaway repositories created.

**Tool calls**
- A grep of docs and comments for claims that ref or worktree listings, or `HasUnpushed`, run git: my context did not hold the rest of the docs. Nothing stale to fix; the hits in `docs/research` are dated measurements.
- A diff grep for added literals, plus the users of `perWorktreeRefPrefixes`: I needed every added line and every user in one view.
- go-git `repository_filesystem.go`, lines 60-140: my context did not show how go-git routes ref paths in a linked worktree.
- The same file's `mapToRepositoryFsByPath`: the first read did not include it.
