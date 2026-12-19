```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**MEDIUM** — `internal/gitrepo/inprocess.go` `commitOf`, the sibling of F11's new `holdsForeignWorktreeRefs` guard. In a linked worktree, `VerifyCommit`, `HasCommit` and the in-process ancestry walk can still answer a per-worktree ref name from the main worktree.
- **Case:** the main and linked worktrees each hold `refs/bisect/bad` or `refs/worktree/x`, and `VerifyCommit("refs/bisect/bad")` is called on the linked checkout.
- **Path:** `commitOf` accepts any plain `refs/` name and calls `repo.Reference`. By F11's premise, go-git reads `refs/` through the common dir only, so it returns the main worktree's commit, where git returns the linked one's. `IsAncestor` takes the same path through `reachesInProcess`.
- **Gap:** the fix guards only the listings (`listsRefsInProcess`). `reflogFile` already excludes `perWorktreeRefPrefixes`, and `commitOf` does not.
- **Fix:** return `errAskGit` in `commitOf` for names under `perWorktreeRefPrefixes`.
- **Not verified:** I did not run this case; it rests on F11's premise, which the fixer's red check showed for listings.

I found nothing else in the changed code:
- Running `git reflog expire` with a missing ref among several exits 255 but still expires the others, as the new `ExpireUnreachableReflog` doc says.
- `refAt`, the duplicate-checkout hand-off, the grafts and replace guards, the upstream refspec check and the new test rows hold on the inputs I traced.

Tool calls (1):
- One `git init` in `.scratch/gitcheck-fix-code-correctness` to run the multi-ref reflog expiry, since my context did not show how git treats a failing ref among several. I removed the repository afterwards.
