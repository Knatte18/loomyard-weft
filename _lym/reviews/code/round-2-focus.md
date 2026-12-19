---
round: 2
focus:
  - "internal/gitrepo/inprocess.go, readsInProcess: settle which repository formats and inherited GIT_* variables (extensions.objectformat, GIT_INDEX_FILE, the object directory variables, GIT_NAMESPACE, GIT_REPLACE_REF_BASE) make an in-process read differ from a git child, and whether the gate, its doc comment and the doc.go fallback paragraph agree."
  - "internal/gitrepo/refscan_inprocess.go (readRefValues, forEachRefInProcess, refTipsInProcess, branchCheckoutsInProcess): settle whether the answers match git in a linked worktree with refs/worktree/ or refs/bisect/ refs, and for a branch checked out in more than one worktree."
  - "internal/gitrepo/inprocess.go commitOf and reachesInProcess, and internal/gitrepo/push.go headOutsideUpstreamInProcess: settle whether they match git for refs/ names with `..` or `.` components, for refs/replace and grafts, and for an upstream remote with no fetch refspec."
  - "The walk limit inProcessWalkLimit and the hand-off to git in reaches: settle whether a test drives a history past the limit and would fail if the hand-off answered false."
  - "internal/fabricengine/broadrig_test.go refAt and its callers, among them tip in broadhostmerge_linux_test.go and commitFileAt in broadsquash_test.go: settle whether a gone or broken repository, or any git error other than an absent ref, still fails the test, and whether any loosened check carries its trailer."
  - "internal/gitrepo/merge.go and internal/gitrepo/treereads.go: settle whether Files and ConflictedFiles match real git with core.ignorecase set, for the pathspec forms isPlainPathspec accepts."
  - "_lym/landing/summary.md against the current tree and `lym gate report --slug git-reads-in-process`: settle whether its figures, checks and fallback claims are true, whether it lists the git processes per subcommand for internal/fabricengine and internal/fabriccli, gives a reason for each read kept on git and each write sequence not batched, and how the tier1 git_calls bar of at most 4,209 for internal/fabricengine stands."
  - "pattern/PATTERN-gitrepo-client-boundary.md, the bullet on local reads that run git: settle whether it agrees with which reads the code now answers in process. In internal/gitrepo, also check that the comment near gogit_test.go:407 and the literals for ref prefixes, HEAD, the reflog directory and the glob characters agree with the code's named constants and behaviour."
---

The entries cover the change from `100899c56edba2873ea7e341b7957010004d3ed1` to HEAD, including whatever fixes land before round 2 reads it.
