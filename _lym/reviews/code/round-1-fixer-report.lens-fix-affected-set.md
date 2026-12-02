```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for F1 and F2, the two findings whose premise is a set, cover every member, not only the sites the review named.

**Findings**

No findings of BLOCKING or MEDIUM severity. Two LOW notes:

1. **LOW, `internal/fabricengine/clone.go` (`checkedOutBranch`, `remoteBranchNames`), F1.**
   - The diff against `main` removed only two `git` branch reads: `git branch --show-current` and `git branch --remotes`.
   - Both are now covered by the `refStorageIsNotFiles` fallback, so the review's two sites are complete.
   - The same go-git ref reads still have no reftable fallback at other call sites.
     `HeadRef` is called at `reconcile.go:456`, `mergeguards.go:117`, `add.go:559`, `addparent.go:58`, `detach.go:147`, `landing.go:128` and `loomcli/landingbranches.go:18`.
     `BranchNames` is called at `originreads.go:240` and `pairparts.go:55`.
   - I did not check whether this branch changed those sites, so they may predate it.
   - Treat this as a scope note, not a defect of the fix.

2. **LOW, `internal/fabriccore/rewrite.go` (`ClassifyRewrite`), F2.**
   - The only both-ways ancestry pair in `ClassifyRewrite` was `(value, originHead)`, and it is now one `relation` call.
   - The remaining `isAncestor` calls ask about different pairs: `(commit, localTip)` and `FirstUnreached`'s `(commit, value)`.
   - `internal/gatecli/green.go:267` and `:269` ask `isAncestor(newest, held)` and then `isAncestor(held, newest)`, which is the same both-ways pattern on one pair.
   - The `git diff main...HEAD --stat` on `internal/gatecli` and `internal/loomcli` printed nothing, so this branch did not touch them. The pattern predates it and is outside the review's set.

**Unchecked:** F3, F4, F5 and F6. Their premises are single sites, not sets, so no search applies.

**Tool calls (3 of 6)**
1. `grep` for `HeadRef`, `BranchNames`, `BranchRefs`, `TagRefs`, `RefSHA`, `CurrentSHA` and `BranchExists` callers outside `internal/gitrepo`. My context lacked the other `go-git` ref read sites.
2. `grep` for `IsAncestor` and `isAncestor` callers outside `internal/gitrepo`. My context lacked the other pairs asked in both directions.
3. `git diff main...HEAD` on `gatecli` and `loomcli`, and on the removed `git` reads in `fabricengine`. My context lacked what this branch changed beyond the files I had read.

No throwaway repositories created.
