# Card 3 — gitrepo-update-stage

**Create:**
- `plan:internal/gitrepo#Repo.StageUpdateIntoIndex` -> `func (r *Repo) StageUpdateIntoIndex(indexFile string, pathspecs []string) error`
- `plan:internal/gitrepo#Repo.HasUnmergedEntries` -> `func (r *Repo) HasUnmergedEntries() (bool, error)`

**Edit:**
- `cmd/lym#gitrepoPinnedRunBoundMethods`
- `internal/gitrepo_test#TestOwnBranchPlumbing`

**Extends:**
- `internal/gitrepo/doc.go`

**Uses:**
- `internal/gitrepo#Repo.StageIntoIndex`

**Intent:**
The two `gitrepo` methods the git request needs that `tent-git-host-runs`' own-branch plumbing lacks: D4's update-mode stage and the unmerged-entry read of D6's `--soft` rule.
Both go in `internal/gitrepo/ownbranch.go`, beside `StageIntoIndex`.

- `StageUpdateIntoIndex` runs `add -u -- <pathspecs>` with `GIT_INDEX_FILE` naming indexFile, `"."` when pathspecs is empty.
- `HasUnmergedEntries` runs `ls-files --unmerged -z`, a read of the index alone that runs no filter, and reports whether it listed an entry.

`cmd/lym/gitrepoboundary_test.go` pins each method whose body calls a runner, so `gitrepoPinnedRunBoundMethods` gains `StageUpdateIntoIndex` and `HasUnmergedEntries`.
`gitrepo/doc.go`'s paragraph on the plumbing writes gains the update-mode stage and the unmerged-entry read.

`TestOwnBranchPlumbing`, tier1, gains a subtest of both:
`StageUpdateIntoIndex` on a copy of the index takes a tracked file's change, leaves an untracked file out and leaves the checkout's own index unchanged,
and `HasUnmergedEntries` answers false on a clean index and true once a conflicted merge left its stages there.
It adds nothing to a tier0 run.

**ImpactSummary:** Two new methods with no caller before card 4, and their rows in the boundary test's pinned list.

**Commit:** 3: Add gitrepo's update-mode stage and unmerged-entry read
