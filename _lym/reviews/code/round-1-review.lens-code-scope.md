```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. Each change in the diff is traced to a goal point of the board entry; there are no `Added after Discussion` entries.

**Per decision (the goal points under `## Goal`, no Added after Discussion entries):**
- G1: add `-c safe.bareRepository=explicit`, `-c submodule.recurse=false` and `-c diff.ignoreSubmodules=all` to `fixedOverrides` in `internal/gitexec/confine.go`. Built by C1.
- G2: state the keys in the package doc's Repository config section. Built by C2. The hunk sits under `// # Repository config` at `internal/gitexec/doc.go:64`.
- G3: the change narrows B1 without closing it. The bounds are: add and the diff plumbing still enter a gitlink, a nested filter driver picked through `.gitattributes` still runs, and a `.git` file's `gitdir:` line still redirects git. Built by C2, whose added `Bound:` lines at `internal/gitexec/doc.go:72-74` state all three.

**Per change:**
- C1: `internal/gitexec/confine.go`, the `fixedOverrides` expansion and the `confinedArgs` doc line. Traces to G1.
- C2: `internal/gitexec/doc.go`, the Repository config lines. Traces to G2 and G3.
- C3: `internal/gitexec/confine_unix_test.go`, `TestRun_EntersNoRepositoryTheCallDoesNotName`. Forced by C1, as the test for the new overrides.
- C4: `internal/gitrepo/gitrepo.go` (`NewBare`, `gitDirArgs`, `bareGitDirArgs`, `slices.Concat` in each run helper) and `internal/gitrepo/doc.go`. Forced by C1. Under `safe.bareRepository=explicit`, a production `gitrepo` handle run inside a bare repository fails unless the call passes `--git-dir`. `gitrepo` had no way for a caller to add a global option, so a bare-aware constructor is the smallest API that keeps the seeding working. The commit message `567995d0` names this reason.
- C5: `internal/fabricengine/seedlocalbares.go`, which switches to `gitrepo.NewBare` at lines 56 and 64. Forced by C1: it is the one production site that runs git inside a bare repository.
- C6: test call sites that now pass `--git-dir=.` or use `NewBare`, plus the test-only `gitArgsFor`, `bareBranchSHA` and `verifiedSHA`. Files: battencli, boardengine, fabricengine `broadrig_test` and `broadsync_test`, gitrepo fetch, push_destination, push, pushround and remoterefslock tests, loomcli, pairteardown. Forced by C1, since these fixtures run git inside a bare repository. Commit `f01c3ff2` gives the reason.
- C7: `cmd/lym/rawgitmutation_test.go`, which bans `gitrepo.NewBare(`. Forced by C4: a new raw construction form would otherwise slip past the existing guard.
- C8: `pattern/PATTERN-gitrepo-client-boundary.md`, the Repository programs rule and a new bullet. Forced by C1, because the rule document lists what every confined child runs with and would otherwise be stale. Whether a rule-text change needed a declared PATTERN change belongs to the affected-set lens.
- C9: commit `8e3285e8`, formatting of the changed files only. Forced by C1 through C8.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it.

**Throwaway repositories created:** none.

**Tool calls:**
- grep of the `// #` headings in `internal/gitexec/doc.go`. The diff hunk did not show which section heading the changed lines sit under, which G2 needs.
