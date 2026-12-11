---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gitrepo/merge.go:101
    summary: Under the new -c diff.ignoreSubmodules=all, gitrepo's staged-change probes (git diff --cached --quiet) exit 0 when the only staged change is a gitlink, so commits and squash landings of a submodule bump are silently skipped or misclassified
    fix: "Add --ignore-submodules=none to each of gitrepo's own index-versus-HEAD probes, keeping diff.ignoreSubmodules=all in fixedOverrides. The sites are internal/gitrepo/merge.go:101 (mergeWithoutCommit's diff --cached --quiet), internal/gitrepo/gitrepo.go:175 (the files commit's diff --cached --quiet -- files), :231 (CommitEmpty), :303 (StageAllAndCommit) and internal/gitrepo/reset.go:111 (diff --cached --quiet HEAD). Put the flag before the -- separator, for example []string{\"diff\", \"--cached\", \"--quiet\", \"--ignore-submodules=none\", \"--\"}. Verified on git 2.53: with a staged gitlink bump, git -c diff.ignoreSubmodules=all diff --cached --quiet exits 0, and the same call with --ignore-submodules=none exits 1. A --cached comparison reads the gitlink SHAs in the index and HEAD, so it does not enter the submodule work tree. Unverified: whether NewPathsIn's diff --cached --diff-filter=A at gitrepo.go:209 and ConflictedFiles' diff --diff-filter=U at merge.go:158 also hide a gitlink under =all. Check both on a scratch repository and add the same flag to any that does. Add one row to an existing gitrepo integration test that stages only a gitlink bump and asserts StageAllAndCommit returns committed=true. Unverified: that the row fails with the flag removed."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/confine_unix_test.go#TestRun_EntersNoRepositoryTheCallDoesNotName
    summary: The new test does not pin submodule.recurse=false; dropping that key from fixedOverrides leaves the test green, because status does not read submodule.recurse
    fix: "In TestRun_EntersNoRepositoryTheCallDoesNotName, after the repository config sets submodule.recurse true, write and commit a .gitmodules file in work. Its content is: [submodule \"sub\"], path = sub, url = ./sub. Then run gitexec.Run([]string{\"grep\", \"-l\", \"-e\", \"2\"}, work) and assert a *GitError with ExitCode 1, meaning no match. With the repository's submodule.recurse=true in effect, git grep recurses and prints sub/f. Verified on git 2.53 with an untracked .gitmodules: the repository config alone printed sub/f, and -c submodule.recurse=false printed nothing with exit 1. Unverified: the same result once .gitmodules is committed, and that the row fails with the key removed from fixedOverrides."
---

### [BLOCKING] Staged gitlink changes vanish from gitrepo's staged-change probes

**Location:** `internal/gitrepo/merge.go:101`, and `internal/gitrepo/gitrepo.go:175`, `:231`, `:303`, `internal/gitrepo/reset.go:111`

**Issue:** `diff.ignoreSubmodules` governs porcelain `git diff`, `--cached` included.
With `-c diff.ignoreSubmodules=all` on every confined child, `git diff --cached --quiet` exits 0 when the index differs from HEAD only by a gitlink.
I reproduced this on git 2.53 in a scratch repository: `add -A` staged `M  sub`, and the probe returned 0, against 1 without the override.
The diff leaves gitrepo's probes unchanged, so:

- `StageAllAndCommit` and the files commit at `gitrepo.go:175` return committed=false and leave the bump staged; `runners.go:538` and `recordsgit.go` reach these.
- `CommitEmpty` breaks its ErrIndexNotEmpty contract: the staged bump goes into its "empty" commit.
- `mergeWithoutCommit --squash` of a branch whose only change is a submodule bump has no MERGE_HEAD and an unmoved HEAD. It is classified `MergeAlreadyUpToDate`, so the landing (`fabricengine/merge.go:469`) records nothing landed and leaves the squash staged.
- `reset.go:111` misreads such an index the same way.

In a hub project with submodules, lym lands the wrong code or none.
The record asks for the key, not for lym's own commit decisions to lose sight of gitlinks.
`--ignore-submodules=none` on these probes keeps the key and restores them.

### [MEDIUM] The confinement test does not pin submodule.recurse=false

**Location:** `internal/gitexec/confine_unix_test.go#TestRun_EntersNoRepositoryTheCallDoesNotName`

**Issue:** The test covers `safe.bareRepository=explicit` and `diff.ignoreSubmodules=all`: dropping either turns it red.
`status` does not read `submodule.recurse`, so dropping that key leaves the test green.
The confined-child rule in `pattern/PATTERN-gitrepo-client-boundary.md` is marked `(test)` and now includes "stays out of submodules".
This key is one of the three confinement keys the record asks for, and nothing catches its loss.
Under the rubric's test economy, this is an uncovered behaviour that guards something critical, so it is MEDIUM.

## Rejected

- PATTERN.md's index line for `PATTERN-gitrepo-client-boundary` (code-affected-set, LOW): the line is a one-line summary that never listed fsmonitor or the diff-program flags either. It stays true, and the background file carries the full rule.
- The bare refusal assertion accepting any `*GitError` (code-correctness, NIT): the next assertion runs `--git-dir=.` in the same directory and succeeds. So the only difference between the two calls is naming the repository, and the refusal assertion already pins the guard.
- Clean-tree checks through `status --porcelain` no longer seeing a modified submodule's work tree: this is the stated effect of the requested `diff.ignoreSubmodules=all`, and the change description acknowledges it.
  A staged gitlink still shows in `status` (verified: `M  sub` under `=all`), so it is not the F1 defect.
- Git calls run with the cwd at a common dir (`replay.go:362`, `destroy.go:2505`, `snapshotuncommitted.go:263`): verified on git 2.53. A cwd of `.git` or `.git/worktrees/<n>` is accepted under `explicit`, and clone, fetch, push and ls-remote against a local bare all still work.

Focus answers:
the three keys land with the record's exact values;
`NewBare` and the seeding change are a necessary consequence of `explicit`, with seedlocalbares the one production site running git inside a bare;
the test edits only add `--git-dir=.` or `NewBare` and loosen no assertion;
both docs state the keys and say B1 is narrowed, with the record's three bounds;
the PATTERN rule matches the code;
the commit messages match the diff and do not overstate the narrowing.
