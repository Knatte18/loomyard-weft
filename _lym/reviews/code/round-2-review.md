---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md#Design decisions
    summary: "The Done-when bar is not met: the latest tier1 git_calls for internal/fabricengine in `lym gate report --slug git-reads-in-process` is 5,404 (septim, 2026-12-19T15:44:48), and the bar is at most 4,209 (half of 8,418). The parent's ruling on F1 accepts about 5,400, and 5,404 bears out its premise, but no Added after Discussion entry settles the held finding."
    fix: "Ruling quoted: \"Accept about 5,400 tier1 git calls for internal/fabricengine, a fall of about 36% from 8,418, as the outcome; the run moves no more reads to chase the 4,209 bar.\" The code bears the premise out: the latest tier1 row is 5,404. The fixer changes no code for this finding. Two choices remain for the run's parent: accept 5,404 as the outcome, as the ruling already does, and settle the held finding with the record it takes; or keep the 4,209 bar, which needs the remaining reads that summary.md's subcommand table keeps on git moved, and fixture-setup git in the fabricengine rig cut, then measured again with lym gate report."
  - id: F2
    carries: F4
    severity: LOW
    class: design
    location: internal/fabricengine/broadrig_test.go#refAt
    summary: "Loosened check, no Loosened-Check trailer: refAt now fails on every git error other than exit 1, but the fix sites, tip in internal/fabricengine/broadhostmerge_linux_test.go:80 and commitFileAt in internal/fabricengine/broadsquash_test.go:286, moved from syncGit, which failed the test on an absent ref, to refAt, which returns an empty string for one. A `before := tip(t, own)` read and a later `tip(t, own) != before` check, as in requireNoCommit, now pass when the branch is absent at both reads."
    fix: "In internal/fabricengine/broadhostmerge_linux_test.go, the tip closure inside TestHostMerge_StepsActOnTheOwnBranchOnly: store `refAt(t, code, \"refs/heads/\"+branch)` in a variable and call `t.Fatalf(\"branch %s is absent in %s\", branch, code)` when it is empty, otherwise return it. In internal/fabricengine/broadsquash_test.go, commitFileAt: do the same with `refAt(t, dir, \"HEAD\")`, failing with HEAD named. I read every tip call site in broadhostmerge_linux_test.go (lines 96-333) and none expects an absent branch, so neither helper loses a case it needs. Unverified: that each test still fails once the code it covers is broken; I did not break the code to check."
  - id: F3
    carries: F5
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md#Figures
    summary: "The Figures section still calls 7,037 and 3,391 the git_calls of a tier1 run as lym gate report gives them. lym gate report gives those two figures only as the tier2 baselines of internal/fabricengine and internal/fabriccli, and the board entry's tier1 before figure is 8,418. The after figure 5,831 is in no row the report prints: its latest tier1 row is 5,404."
    fix: "In _lym/landing/summary.md, under ## Figures: label 7,037 and 3,391 as the tier2 baselines `lym gate report` gives, or replace the fabricengine before figure with the board entry's tier1 8,418 and mark fabriccli's tier1 before figure as not reported. Name where 5,831 and 3,012 come from: the host, the tier and that it was a local run with no test skipped, since the report's latest fabricengine tier1 row is 5,404 on septim. Say in one line that the fall misses the 4,209 bar and that the parent's ruling on F1 accepts about 5,400. The fixer's reason for keeping 5,831, that the farm run skipped three Landlock tests, is kept. Unverified: that the 5,404 row skipped those tests; lym gate report prints no per-package skip count."
prior:
  - id: F1
    status: open
    answer: "Held by the parent, and no added entry is listed. The ruling accepts about 5,400, and the latest tier1 row of 5,404 bears out its premise. Carried as F1 at MEDIUM for the parent to settle."
  - id: F2
    status: resolved
    answer: "branchCheckoutsInProcess uses localHeadsPrefix, reflogFile uses plumbing.HEAD and reflogDirName, and isPlainPathspec uses refGlobCharacters."
  - id: F3
    status: resolved
    answer: "I accept the fixer's reason. go-git v5.19.1's verifyExtensions (repository_extensions.go) knows only noop and noop-v1, so git.Open refuses any repository with an extensions.objectformat key, and every in-process read falls back to git. gitReadEnvVars names the GIT_* variables, and readsInProcess refuses when any of them is set."
  - id: F4
    status: open
    answer: "refAt now fails on every git error other than exit 1, as asked. The absent-ref fold that F4's summary also named stays loosened in tip and commitFileAt. Carried as F2."
  - id: F5
    status: open
    answer: "I accept the reason for keeping 5,831 over the farm row. The before figures are still the tier2 baselines, called tier1. Carried as F3."
  - id: F6
    status: resolved
    answer: "The summary holds the per-subcommand census for both packages. Its fabricengine and fabriccli columns sum to 1,912 and 890, the runner rows it gives."
  - id: F7
    status: resolved
    answer: Every read subcommand kept on git has its reason in the subcommand table.
  - id: F8
    status: resolved
    answer: "expireRealignedReflogs now passes every held ref and HEAD to one ExpireUnreachableReflog run. The summary's Design decisions section lists each other write sequence it examined, with its reason."
  - id: F9
    status: resolved
    answer: The bullet drops the ref and worktree listings and names the reads that now answer in process.
  - id: F10
    status: resolved
    answer: "TestHasUnpulled's row 'HEAD further ahead of upstream than a walk in process visits' stacks InProcessWalkLimit+1 commits on the upstream and expects false. A hand-off that answered false at the limit would read the upstream as unreachable and give true, so the row fails."
  - id: F11
    status: resolved
    answer: "holdsForeignWorktreeRefs hands a linked worktree with per-worktree ref directories to git. commitOf and reflogFile skip the per-worktree prefixes, and the parity row checks RefTips and VerifyCommit in a linked worktree."
  - id: F12
    status: resolved
    answer: branchCheckoutsInProcess answers false when two worktrees name one branch, and the parity fixture adds a second worktree on main.
  - id: F13
    status: resolved
    answer: "commitOf refuses names that fail plainRefPath, and reachesInProcess hands off when a refs/replace/ ref or info/grafts is present. A `..` inside one component, such as refs/heads/a..b/c, still passes plainRefPath. I checked git 2.53: it refuses that name, while go-git would resolve a file of that name. Git never writes such a file, so the gap reaches only a hand-made ref."
  - id: F14
    status: resolved
    answer: "upstreamMappedByRefspec is needed: remoteTrackingRef maps a remote with no fetch refspec to refs/remotes/<remote>/<branch>, so UpstreamSHA resolves an upstream git's @{u} rejects. The new TestHasUnpulled row covers it."
  - id: F15
    status: resolved
    answer: "The sentence is gone. The comment's remaining list, CurrentSHA, CurrentBranch (on-branch), SHAExists and ChangedFilesSince, matches the subtests at gogit_test.go:413-458."
---

### [MEDIUM] The Done-when bar of 4,209 tier1 git calls is not met, and the held finding stays open

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** `lym gate report --slug git-reads-in-process` gives 5,404 as the latest tier1 `git_calls` of `internal/fabricengine` (septim, 2026-12-19T15:44:48).
That is a fall of about 36% from 8,418 and misses the board entry's halving bar of 4,209.
The parent's ruling on F1 accepts about 5,400, and the figure bears out its premise.
F1 is held, and no Added after Discussion entry settles it, so it is carried for the parent at a lower severity.

### [LOW] An absent ref no longer fails the tip and commitFileAt helpers

**Location:** `internal/fabricengine/broadrig_test.go#refAt`

**Issue:** refAt now fails on every git error other than exit 1, as round 1 asked.
`tip` (`broadhostmerge_linux_test.go:80`) and `commitFileAt` (`broadsquash_test.go:286`) used to call `syncGit`'s rev-parse, which failed the test on an absent ref.
They now call refAt, which returns an empty string for one.
`requireNoCommit` takes `before := tip(t, own)` and later checks `tip(t, own) != before`.
With the own branch absent at both reads, that check now passes where it used to stop the test.
No commit in the range carries a `Loosened-Check:` trailer.

### [MEDIUM] The change description's before figures are tier2 baselines called tier1

**Location:** `_lym/landing/summary.md#Figures`

**Issue:** The Figures table opens "The `git_calls` of a tier1 run of each package, as `lym gate report` gives it".
Its before column, 7,037 and 3,391, matches `lym gate report`'s tier2 baseline `git_calls` for `internal/fabricengine` and `internal/fabriccli`.
The board entry gives the tier1 before figure as 8,418 and the tier2 as about 7,000.
The fabricengine after figure, 5,831, is in no row the report prints: its latest tier1 row is 5,404.
fabriccli's 3,012 does match its latest tier1 row.
The fixer's reason for keeping 5,831, that the farm row comes from a run that skipped three Landlock tests, may hold.
The description should still name that run, so a reader can check it.

## Not raised this round

These are defects in changed hunks that fall below the incremental round's BLOCKING-only bar for new findings.
They are listed so the run's parent can file them as notes.

- `internal/gitrepo/refscan_inprocess.go#describeRefValue` peels an annotated tag one level.
  git 2.53's `%(*objecttype)` and `%(*objectname)` peel a nested tag down to its commit: I checked this in a scratch repository, where a tag of a tag listed `*objecttype` as `commit`.
  So for a nested tag, `ForEachRef` answers `PeeledType: tag` in process where git answers `commit`, and `RefEntry.Commit()` reports no commit.
  The parity row covers only a single-level annotated tag.
- `internal/gitrepo/inprocess.go#reaches` hands off a shallow history only when a parent object is missing.
  A commit listed in `shallow` whose parents are in the store, as after a depth-limited fetch into a repository holding an older full history, has no parents to git but is walked through by go-git.
  The summary's sentence that a shallow history sends the question to git claims more than that.
- `internal/gitrepo/inprocess.go#gitReadEnvVars` lacks `GIT_ICASE_PATHSPECS`.
  A git child inherits it, since `childEnv` drops only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS`, and it makes `ls-files` pathspecs case-insensitive, which the in-process `Files` read does not follow.
  Without that variable, `core.ignorecase` changes nothing: `git -c core.ignorecase=true ls-files -- BASE.txt` matched nothing for a tracked `base.txt`, so the plain-pathspec match agrees with git.
- `internal/gitrepo/doc.go`: the new paragraph about reads that answer in process stands between the list of reads that run git and the sentence "So does the fast-import chain writer".
  That sentence now reads as continuing the in-process paragraph.
- `refGlobCharacters` now serves pathspecs too (`isPlainPathspec`), so the name no longer says what it holds.
  The `"refs/"` literal repeats in `commitOf`, `readRefValues` and `reflogFile`.
  I judge it no PATTERN-code-conventions violation, since git fixes that namespace and it cannot go stale.

## Focus verdicts

- readsInProcess: a git child and an in-process read differ under the inherited variables `gitReadEnvVars` names, and gitexec's `childEnv` passes all of them through.
  go-git refuses every `extensions.*` key but noop, so an object-format or ref-storage extension already fails the open and falls back to git.
  The gate, its doc comment and doc.go's fallback paragraph agree, bar `GIT_ICASE_PATHSPECS` above.
- The refscan reads in a linked worktree with `refs/worktree/` or `refs/bisect/` refs hand off to git, as does a branch checked out in two worktrees.
  The parity row checks this against git.
- commitOf refuses names with a `.` or `..` component, and reachesInProcess hands off on replace refs and grafts.
  An upstream remote with no fetch refspec hands off as well.
  The remaining gap, a `..` inside one component, needs a ref file git never writes.
- The walk limit: TestHasUnpulled drives a history past inProcessWalkLimit, and its first long-history row would fail if the hand-off answered false.
- refAt: a gone or broken repository still fails, since rev-parse exits 128 there and refAt calls `t.Fatalf`.
  The open gap is the absent-ref fold in tip and commitFileAt (F2).
- `Files` and `ConflictedFiles` match git under `core.ignorecase`, which `ls-files` pathspec matching ignores.
  go-git refuses a split or sparse index, whose `link` and `sdir` extensions are lower-case and so mandatory.
- The summary lists the git processes per subcommand and gives a reason for each read kept on git and each write sequence not batched.
  Its figures are F3, and the 4,209 bar is F1.
- The PATTERN bullet agrees with which reads answer in process.
  The gogit_test.go comment matches its subtests.
  The ref-prefix, HEAD, reflog-directory and glob literals the round-1 review named now use named constants.
