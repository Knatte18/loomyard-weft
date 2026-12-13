```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. For each finding fixed as proposed, I tried to build a concrete case where the proposed change is wrong.

**Proposals challenged:** F3, F4, F5, F7, F8, F9, F10, F12, F13, F14, F15, F16, F17, F1, F2. F6 and F11 were fixed differently, so they are outside this lens.

1. **MEDIUM — the symlinked directory still reaches another worktree's paths (F5).**
   - Changed text: D4, "The shim turns the effective directory into the request's pathspecs: it rewrites each pathspec relative to the worktree root". The `-C` refusal now covers only `-C`.
   - Case: wt1 has a link `lnk` pointing to `../wt2`. From wt1/lnk, git resolves the current directory physically. The probe gave `git rev-parse --show-toplevel` = `.../wt2` and an empty prefix.
   - So `git add new` run in wt1/lnk is rewritten to the root-relative path `new`. The host stages it in wt1, the identity record's worktree, and not wt2/new as the agent meant. The result is a silent wrong stage or a "did not match" error.
   - D4's refusal of another checkout names only `-C`. It should cover any effective directory whose toplevel is not the session's worktree.
   - Evidence: the probe in `.scratch/gitcheck-fix-proposal`.

2. **MEDIUM — the confinement has no grant for the private index copy (F4 with F10).**
   - Changed text: D7. The stage runs "against a private copy of the worktree's index". The confinement grants only the worktree root, its admin dir, `objects` and read on the common dir.
   - If the copy lives outside those paths, the confined `git add` cannot read or write it, so every stage fails.
   - If it lives in the admin dir, the tent can write it, and a gitlink planted after the check reaches the add, which defeats the copy.
   - D7 must name a host-only location for the copy and grant it `[read, write]`.

3. **MEDIUM — moving the copy over the index skips git's `index.lock` (F4).**
   - Changed text: D7, "moves it over the worktree's index by rename".
   - Case: any in-tent process that refreshes the index holds `index.lock` and later renames it over `index`, for example an editor's background `git status`. If that rename lands after the host's, the brokered stage is lost silently.
   - The host should take `index.lock` as git does and write the result through it.

4. **MEDIUM — any gitlink in the index refuses every stage in a repository with submodules (F4).**
   - Changed text: D7, "refuses when the copy holds a gitlink". The Decide row scopes the check to the stage's paths, but D7 checks the whole index.
   - Case: a code store with even one submodule can never stage or run `commit -a` from a tent. The record states no such bound, and the two scopes disagree.
   - Either state the loss as a bound or scope the host check to the stage's paths. With the private copy, scoping to the paths does not reopen the gap.

5. **MEDIUM — pairs made under an earlier branch prefix lose their own branch (F12).**
   - Changed text: D6, "the first of `fabriccore.PairBranchNames(<branch prefix>, <slug>)` that exists as a local branch".
   - `PairBranchNames` returns only `[prefix+slug, slug]` (`internal/fabriccore/pairbranch.go:13-17`).
   - The `PairTaskBranch` doc says the pair read exists so that "a pair made under any earlier prefix stays recognised" (`internal/fabricengine/pairbranch.go:27-29`).
   - After a prefix change, a live pair on `old/slug` finds no own branch, so every brokered commit refuses.

6. **LOW — `--no-verify` suppresses `prepare-commit-msg`, unlike git (F7).**
   - Changed text: D4, "Before forwarding a commit without `--no-verify`, the shim … runs … `pre-commit`, `prepare-commit-msg` … and `commit-msg`".
   - githooks(5) says `prepare-commit-msg` "is not suppressed by the --no-verify option".
   - A hook that inserts an issue id is dropped on `--no-verify` commits.

7. **LOW — the two reset definitions disagree on a detached HEAD (F13).**
   - Changed text: D6, "A ref-moving reset is one whose target differs from the own branch's tip" and "A reset given no commit, or `HEAD` … is never ref-moving".
   - Case: HEAD is detached at X, which is not the tip. `git reset --hard` passes, but `git reset --hard X` names the same commit and is ref-moving, so it is refused with no way forward.

8. **LOW — the host reset can wait on a held remote-refs lock past the exchange cap (F8).**
   - Changed text: D7, which takes the remote-refs lock before the swap.
   - Fetch and push hold that lock across network retries (`internal/fabricengine/originreconcile.go:69`). A reset waiting on it can outlast creel's cap and land after the client has given up.
   - D7 should try the lock and, when it is held, refuse with a retry way forward instead of waiting.

Throwaway repository created and removed: `.scratch/gitcheck-fix-proposal`.

Tool calls:
- One Bash call. It read `fabriccore.PairBranchNames`, which my context lacked; only its caller was shown. It also probed git's toplevel through a symlinked current directory, which needed a live git.
