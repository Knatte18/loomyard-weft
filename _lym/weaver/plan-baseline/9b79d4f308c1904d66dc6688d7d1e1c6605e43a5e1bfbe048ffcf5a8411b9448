# Card 6 — find-landing

**Create:**
- `plan:internal/fabricengine#LandingSearch` -> `type LandingSearch struct`
- `plan:internal/fabricengine#LandingNoNetChange` -> `const LandingNoNetChange = "the task's commits add no net code change against their merge base with the parent"`
- `plan:internal/fabricengine#LandingNotFound` -> `const LandingNotFound = "no commit on the parent branch's first-parent history holds the task's work"`
- `plan:internal/fabricengine#Fabric.FindLanding` -> `func (f *Fabric) FindLanding(parentBranch, keptTip string) (LandingSearch, error)`
- `plan:internal/fabricengine#Fabric.CommitTime` -> `func (f *Fabric) CommitTime(sha string) (time.Time, error)`
- `plan:internal/fabricengine_test#TestFindLanding` -> `func TestFindLanding(t *testing.T)`

**Uses:**
- `internal/fabricengine#Fabric.HoldsWork`
- `internal/fabricengine_test#TestHoldsWork`
- `internal/fabricengine_test#buildReconcileFixture`
- `internal/fabricengine/doc.go`

**Intent:** D5's no-record rule, found through fabric, beside `Fabric.HoldsWork` in `parenttips.go`.

- `LandingSearch` holds `Commit string` and `None string`: the landing commit, or, when none is found, one of `LandingNoNetChange` and `LandingNotFound`, which the index row carries as its reason.
- `FindLanding(parentBranch, keptTip)` works in the pair's code repository over one bounded list: parentTip is the commit `refs/heads/<parentBranch>` names, base is `f.code.MergeBase(keptTip, parentTip)`, and the list is the first-parent commits of `f.code.Log(parentTip, gitrepo.LogQuery{FirstParent: true})` (newest first), taken newest first down to and including the first one base reaches (`f.code.IsAncestor(c, base)`). base need not sit on the first-parent chain, as after a `--no-ff` merge whose second parent is keptTip, so the list ends at the first commit base reaches, never at base itself. No commit below that boundary can qualify: every one is an ancestor of base, and an ancestor of base that has keptTip as an ancestor equals keptTip. So the `git merge-base --is-ancestor` processes follow the commits the parent gained since the task forked, not the parent's age; the in-process `Log` read still walks the whole first-parent history, which spawns nothing.
  It walks the list oldest first and puts ancestry first: it answers the oldest commit that has keptTip as an ancestor (`f.code.IsAncestor(keptTip, c)`).
  When none has, as after any squash landing, the squash fallback runs: when `HoldsWork(base, keptTip)`, keptTip adds no net change and it answers `None: LandingNoNetChange`. Otherwise it walks the same list oldest first, the boundary commit excluded, and answers the oldest commit that holds the task's work by `HoldsWork(c, keptTip)` while its first parent does not. With no such commit it answers `None: LandingNotFound`.
  A ref or commit that does not resolve is an error naming it. It writes nothing.
- `CommitTime(sha)` returns sha's committer time in UTC, read through `f.code.Log(sha, gitrepo.LogQuery{Limit: 1})`.

Test: `TestFindLanding` (tier 1, `t.Parallel`, rows over `buildReconcileFixture` with `gitkit.Git`, as `TestHoldsWork` builds its squash), each row's expected commit taken from the SHA the row's own git step made:
- a task branch merged into the parent with `--no-ff`, then another commit on top: the merge commit.
- a task squashed into the parent, then another commit on top: the squash commit.
- a task whose commits revert themselves: `LandingNoNetChange` and no commit.
- a task never merged: `LandingNotFound`.
- `CommitTime` of the merge commit equals the time `git show -s --format=%cI` prints.
A new test, since `TestHoldsWork` pins a two-commit predicate and this a history search.

**Commit:** 6: Find a run's landing commit on the parent's first-parent history
