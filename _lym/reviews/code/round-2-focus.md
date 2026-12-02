---
round: 2
focus:
  - "internal/fabricengine/clone.go, checkedOutBranch and refuseUncheckedOutWarpClone: both read through go-git (gitrepo.HeadRef, gitrepo.BranchNames) where they once ran git. Settle whether each still answers correctly, or refuses as before, when the repository's ref storage is not files, and whether the fallback internal/fabricengine/snapshotread.go readLocalRefs uses for that case is followed."
  - "internal/fabriccore/rewrite.go ClassifyRewrite, driven from internal/fabricengine/reflog.go classifyRewrite: settle whether each earlier reflog value is judged against origin's head with one ahead-and-behind read, and whether the change description's claim that such pairs ask once holds at this site."
  - "internal/gitrepo/gitreads_integration_test.go TestGitReads: settle whether the worktree-list parser's Detached and Prunable labels, CountCommits with TipRefs and IgnoreMissing, and Files with CollapseDirs are each reached by a row, given that clone.go's data-loss guard relies on them."
  - "pattern/PATTERN-gitrepo-client-boundary.md and _lym/landing/summary.md: settle whether the section's Rule line and bullets agree with each other, and whether every claim in the Tests section of the change description is borne out by the diff stat."
---

The focus lists the changed sites of the first round's findings so the second round checks them in the code as it now stands.
