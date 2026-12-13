```yaml
lens: fix-proposal
outcome: reported
```

Fork task: challenge the reviewer's proposals the fix carried out (fix-proposal lens).

1. **MEDIUM. D7's floor re-read, from F4 as proposed.** The changed text is "the branch's origin tracking ref and origin's tip for the branch, read with `ListRemote`. It refuses with nothing changed when the target does not contain both, or when origin cannot be read."
   - The rule breaks resets in two cases. A hub that has no reachable origin now refuses every ref-moving reset. So does a branch that was never pushed, where origin has no tip and "contain both" has no second commit to check.
   - D6 still gives the floor for a missing tracking ref as "its merge base with its parent branch", but D7 now refuses before that fallback can apply.
   - Evidence: D6 says "the floor is the tip of the branch's origin tracking ref, or its merge base with its parent branch when no tracking ref exists". D10 notes the hub's push-skip setting exists, so hubs that never reach origin are real.
   - What would fix it: when origin has no tip for the branch, or the hub pushes nothing, use D6's floor alone. Only an origin read that fails where a tip is expected should refuse.

2. **MEDIUM. D10's refusal sentence, from F2(c).** The changed text is "Every `lym fabric` verb that writes the code store … refuses inside a tent when the common dir of the repository it acts on is `LYM_CODE_STORE`, whatever the role."
   - Read literally, this refuses the merge task writer's `merge-in`, `merge-stage`, `merge --continue` and `merge --abort`. Those verbs act on the session's own code store, and the first D10 bullet routes them to the host as `fabric-merge`.
   - The sentence needs "other than the verbs routed above".
   - "Whatever the role" also refuses every orch-run `lym fabric` write verb in a tent, not only `add`, which is the only one the Bound and Open risks name. The fixer's own search left orch verbs other than `add` unverified.

3. **LOW. D4's toplevel check against `LYM_WORKTREE`, from F6.** The changed text is "has a toplevel other than `LYM_WORKTREE`".
   - D3 compares common dirs by resolved real path. This comparison is not stated as real-path. `rev-parse --show-toplevel` answers a physical path, so a `LYM_WORKTREE` set through a symlinked path would refuse every forward.
   - Evidence: D3 says "compared by resolved real path", and the new check has no such clause.

4. **LOW. D7's host-git policy placeholder `stage_dir`, from F5.** The changed text is "Its placeholders are `worktree`, `git_dir`, `git_common_dir` and `stage_dir` (new)… One policy serves every operation".
   - tenter refuses a start whose declared placeholder has no value. Evidence: `internal/tenting/tenting.go`, `ForAgent`'s doc, "tenter refuses a declared placeholder with no value".
   - A reset's confinement still needs a `stage_dir` value, but D7 says only that a stage makes the private directory.

Checked with no finding:
- F2(a), the in-tent `MergeTree` against a private object directory. Both callers compare only tree IDs, which are content hashes, so trees written to the private directory still compare correctly. Evidence: `internal/websterengine/gitwrap.go:202-213` and `internal/fabricengine/parenttips.go:199-210,327-331`.
- F1, abort's target equal to the tip, the `IsMergeTaskWriter` admission, and conclude's ancestor check. Rewriting `warp_source` to an older ancestor harms only the session's own run, and webster's clean-merge check flags such a merge.
- F7, the per-mode reset steps and the new refusal for a reset that moves no ref.
- F3, the stage-form criterion row.

I created no throwaway repositories.

Tool calls:
- Read `gitwrap.go` after its `MergeTree` call and the `MergeTree` uses in `parenttips.go`, to see whether the merged tree is read back through go-git. My context held only the call line.
- Grepped `orch-role.md` for orch fabric verbs and gitrepo for go-git tree reads. My context lacked both; the grep returned nothing useful.
