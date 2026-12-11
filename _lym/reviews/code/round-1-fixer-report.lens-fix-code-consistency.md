```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 fix covers every member of its set, the index-versus-HEAD and gitlink-sensitive probes, and that siblings agree.

**Finding: MEDIUM — `internal/websterengine/gitwrap.go:558` was left unfixed.**
- It runs `gitexec.Run([]string{"diff", "--name-only", "-z", "HEAD", "--"}, worktree)`. That compares the working tree and index against HEAD, and `diff.ignoreSubmodules=all` hides a gitlink bump there.
- I did not read the function's purpose, so I can't tell whether a hidden gitlink there lands wrong code. It is a twin of the fixed `StagedPaths` and `PathsBetween` reads, and it is outside the review's named sites.

**Finding: LOW — `internal/websterengine/gitwrap.go:391` was left unfixed.**
- It runs `diff --quiet <base> -- path` to decide whether a path changed against a base. A gitlink path under `=all` would read as unchanged.
- It only matters if `path` can be a submodule, which I did not check.

**Checked and consistent**
- All nine `gitrepo` sites now carry `--ignore-submodules=none`: `merge.go:101` and `:158`, `gitrepo.go:175`, `:209`, `:231` and `:303`, `reset.go:111`, and `treereads.go:168` and `:184`.
- The other `gitrepo` diffs are `numstat` and patch reads between two commits at `treereads.go:257`, `:298` and `:335`. Under `diff.ignoreSubmodules=all` they would also hide a commit-to-commit gitlink change. They are outside the review's index-versus-HEAD premise and stay as they were.
- The `status --porcelain` callers (`gitwrap.go:234` and `:249`, `verifytree/verify.go:358`, `statusreads.go:64`, `treestream.go:91`) are the review's accepted-and-rejected case. A staged gitlink still shows there.
- `merge.go:44`'s doc comment says "`git diff --cached --quiet`" and omits the flag. It is still true, so nothing is stale.

**Unchecked sets**
- The `fabricengine/refscanner.go:500` flag allowlist for `diff` has no `--ignore-submodules` entry. I did not check whether it validates lym's own git calls or only agent shell commands. If it covers lym's own calls, the new flag would be rejected.
- `internal/commentlint/diff.go:34` and `internal/impactset/targets.go:128` run `diff --name-status <base>`. Whether a hidden gitlink matters there I did not determine.

**Throwaway repositories:** none created.

**Tool calls**
1. `grep -rnE` over non-test `*.go` for `"diff"`, `"status"`, `"diff-index"` and `"diff-files"` — my context held no listing of git-probe callers outside `gitrepo`, and this was the finding's own set search.
