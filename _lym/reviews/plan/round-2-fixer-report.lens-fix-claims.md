```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims added or rewritten by this round's fix hold against HEAD.

1. **MEDIUM** — card 7, Inputs ("with `RealPath` applied to each path it gives"), and card 8, `realLookups` ("`RealPath` is applied to non-empty values only").
   - Both now apply `RealPath` to `Prefix`, which is relative to the worktree root.
   - `RealPath` is `filepath.EvalSymlinks` with a cleaned-path fallback, so a relative `Prefix` resolves against the shim process's cwd, not the effective directory. With `-C`, a symlink of the same name in that cwd would rewrite the pathspecs wrongly.
   - Limit both sentences to `CommonDir` and `Toplevel`.

2. **MEDIUM** — card 2, `RealGit` ("answers the first `git` on PATH that is no shim").
   - The method it keeps, `exec.LookPath(filepath.Join(entry, "git"))`, breaks this for a `.` entry. `Join(".", "git")` is `"git"`, so `LookPath` searches the whole PATH and can answer the shim that was just skipped.
   - The `LookPath` clause predates this fix; the guarantee sentence was rewritten by it.
   - Skipping non-absolute entries, or joining so the separator is kept, would make the sentence true.

The other claims I checked hold:
- The state root comes from `LYM_STATE_HOME`, `XDG_STATE_HOME` or `HOME`.
- A bare repository found from the cwd under `safe.bareRepository=explicit` exits 128 with no stdout.
- A bare repository named by `--git-dir` prints the common dir and then exits 128.
- `internal/gitkit`'s hermetic config sets no `safe.bareRepository`, so the bare-repository `symbolic-ref` row can succeed through the exec'd git.

Tool calls (3 of 6):
- A grep for `HermeticGitEnv` under `internal/testkit/gitkit`, which does not exist: my context did not show the hermetic env.
- A repo-wide grep that found it in `internal/gitkit/hermetic.go`, for the same reason.
- A `rev-parse` check in a throwaway bare repository: my context showed only the non-bare `.git` case.

I created `.scratch/gitcheck-fix-claims` and removed it.
