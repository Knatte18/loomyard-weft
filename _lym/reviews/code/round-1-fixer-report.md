---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit `gitrepo: fix F1`): added `--ignore-submodules=none` to the index-versus-HEAD probes in `internal/gitrepo`.
  The sites are `mergeWithoutCommit`, `StageAndCommit`, `CommitEmpty`, `StageAllAndCommit` and `NewPathsIn`, the `CherryPick` probe in `reset.go`,
  and two sibling reads in `treereads.go`, `StagedPaths` and `PathsBetween`, which hide a gitlink the same way.
  Added the step `StageAllAndCommit commits a staged submodule bump` to `TestCommitAndReadPrimitives`.
  Red-checked: with the flag removed from `StageAllAndCommit`, that step failed with `StageAllAndCommit() = ("", false)`; the flag is restored.
- The review left `ConflictedFiles` unverified.
  A scratch repository showed an unmerged gitlink lists under `diff.ignoreSubmodules=all` without the flag,
  so a follow-up commit (`fork-proposal LOW`) removed the flag from `ConflictedFiles`, where it would only make git enter submodule work trees.
- F2 (commit `gitexec: fix F2`): `TestRun_EntersNoRepositoryTheCallDoesNotName` commits a `.gitmodules`, sets `submodule.active=.` and asserts `grep -l -e 2` exits 1.
  `submodule.active` is an addition to the proposed fix: without it git grep never recurses, and the row passed with the key broken.
  Red-checked: with `submodule.recurse=true` in `confine.go`, the test failed at the grep assertion; the key is restored and `git diff` showed only intended changes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `websterengine/gitwrap.go:558` `dirtyTrackedPaths`: disputed, every fix worse.
- fix-code-consistency, LOW, `websterengine/gitwrap.go:391` `worktreePathDiffers`: disputed, every fix worse.
- fix-code-consistency, unchecked sets (`refscanner.go:500`, `commentlint/diff.go:34`, `impactset/targets.go:128`): not findings; they name no defect.
- fix-proposal, LOW, `ConflictedFiles` flag: fixed differently (flag removed after a scratch check).
- fix-proposal: no other findings.

## Disputed

- Ground `every fix worse`, the two consistency findings on `gitwrap.go:558` and `:391`:
  both run `git diff` against the working tree, not `--cached`.
  `--ignore-submodules=none` there makes git enter each submodule's work tree, the entry the requested `diff.ignoreSubmodules=all` exists to stop.
  The review's rejected list names that effect as intended (`Clean-tree checks ... no longer seeing a modified submodule's work tree`).
  `dirtyTrackedPaths` is documented as listing tracked files whose content differs.
  Evidence: `internal/websterengine/gitwrap.go:553-558`, `internal/websterengine/gitwrap.go:387-391`.

## Deferred

None.

## Rulings

None.
