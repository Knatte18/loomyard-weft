```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I ran each added or changed function on a concrete input and checked the callers of each changed signature.

**Finding 1: MEDIUM.** The changed text is `addSteps.readHead` (add.go, around the `_, shaErr := repo.CurrentSHA()` line), which now takes the branch from `reader.headRef`.
- **Summary:** on a repository whose ref storage is not `files`, an unborn branch is read as born, with no error.
- **Evidence:**
  - `headRef` now succeeds on such a repository through `HeadBranchThroughGit`.
  - `repo.CurrentSHA()` runs through `readGoGit`, which fails with a wrapped `git.ErrUnknownExtension` on that storage. `LocalConfig`'s fallback in remote.go relies on the same failure.
  - `readHead` discards `shaErr` except for `errors.Is(shaErr, gitrepo.ErrNoCommits)`, so `HeadDetachedUnborn` is false for an unborn branch.
  - Before the fix, `HeadRef` failed first and `readHead` returned an error, so the failure was loud. Now it passes silently, and the "unborn HEAD" refusal is skipped.
- **Related:** addparent.go is not silent here. Its `!facts.DetachedOrUnborn && shaErr != nil` check still returns an error. Detach.go's `repo.CurrentSHA()` also fails loudly.
- **Unverified:** the unknown-extension error from `CurrentSHA` is inferred from `LocalConfig`'s fallback and go-git's behaviour; I did not run it on a reftable repository.

**Checked, no defect:**
- `HeadBranchThroughGit`:
  - A branch, a detached HEAD (exit 1 under `-q`, confirmed by the fixer's red-check) and an unborn branch all answer correctly.
  - Any other git failure is wrapped and returned.
  - `TestHeadBranchThroughGit` fails when the exit-code check is broken (`ExitCode == 99` in the fixer's red-check).
- `refTip`, `branchTip` and `branchExists`:
  - Files storage maps an absent ref to an empty SHA; other storage reads through `RefObject`.
  - `judgeBranch` still fails on an absent local branch, now with a `gitrepo.ErrRefNotFound`-wrapped error.
  - `originTargets` still skips an absent tracking ref.
- Signature changes: every caller of `inspectPair`, `weftBranchExists`, `localBranchExists`, `readBranchFrom`, `originTargets`, `judgeBranch`, `readPairTaskWorktree`, `readPairRecordsWorktree` and `firstLocalPairName` is updated. The build and vet passed. Gate tiers 0, 1 and 2 over `gitrepo`, `fabricengine`, `loomcli` and `cmd/lym` passed.
- `readBranch(dir)` builds a fresh reader with an empty hub path. That is safe because only `readPendingTeardowns` reads the hub path.
- `weftBranchExists` still reports false on a failed read.

**LOW note, not a finding:** `headRef` now calls `dotgit.ListWorktrees` once per fresh reader. `readBranch` makes a new reader per call, so each call repeats that listing, including in per-entry loops. A bare repository or a relative `dir` now errors in `filesRefStorage`, where go-git's `HeadRef` used to answer. The tiers I ran passed, so no caller I could see hits this.

**Throwaway repositories created:** none.

**Tool calls made beyond context:** none.
