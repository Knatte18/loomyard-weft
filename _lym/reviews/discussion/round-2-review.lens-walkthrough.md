```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran one concrete case through each decision, D1 to D11, step by step and checked whether each end state meets the decision's purpose.

**Per-decision list**
- **D1**, a tented Claude session runs `git status`. The shim directory comes first through `tentaccount.go`'s environment, and the env file keeps it ahead of the lym bin dir. Purpose met.
- **D2**, a `gitexec` spawn inside a tent with the shim directory first on PATH. The shared resolver skips the shim root. Purpose met.
- **D3**, `git commit -m x` in the task worktree. One real-git common-dir read is compared with `LYM_CODE_STORE`, so the commit is routed. Purpose met.
- **D4 (hooks)**, `git commit -m x` with a `pre-commit` hook that runs `git add`. The shim writes `COMMIT_EDITMSG` and runs the hooks with `GIT_DIR` and `GIT_INDEX_FILE` set. The hook's `add` is forwarded, then the commit. Purpose met at the root. The shim's toplevel check has no named input (finding 4).
- **D4 (`-a`)**, `git commit -am x`. It runs as an update-mode stage, then the hooks, then the commit. Purpose met, but the host stage step itself breaks (finding 1).
- **D5**, the typed stage, commit and reset carry no directory. Purpose met.
- **D6**, `git reset --hard HEAD~1` over one unpushed commit. It is ref-moving, contains the floor and is an ancestor of the tip, so it is allowed. Purpose met.
- **D7 (stage)**, `git add sub/f`. The host takes `index.lock`, copies the index into the state dir and runs `git add` with `GIT_INDEX_FILE` set to the copy. That add needs to create `&lt;copy&gt;.lock` beside the copy, which a grant on the copy file alone does not allow. **Broken.**
- **D7 (soft reset)**, `git reset --soft HEAD~1 &amp;&amp; git commit -m squash`. The host updates the index from the target tree for every ref-moving reset, so `--soft` acts as `--mixed`. **Broken.**
- **D8**, the real git called by full path writes a ref and fails on the grants. Purpose met.
- **D9**, a start under an old approved policy is refused, naming `_tenter/`. Purpose met.
- **D10 (`fabric-merge`)**, `merge-in`, a conflict, `merge-stage`, then `merge --continue` on the host. Each step's input matches what the step before it produces. Purpose met as a flow.
- **D10 (`webster-reset`)**, Master runs `lym webster reset --to report-head --batch 3` in a tent. The verb takes the state-mutation lease before planning, then waits on a host run that needs the same lease. **Broken.**
- **D11**, the run files a note in `closed-area`. Purpose met.

**Findings**

1. **MEDIUM, design, `_lym/discussion/decision-record.md:194-198` and `:207-208` (D7 stage).** D7 grants `[read, write]` on the private index copy as a file. git writes an alternate index by creating `&lt;copy&gt;.lock` in the copy's directory and renaming it over the copy, so every host stage would fail.
   - Evidence, probe on git 2.53.0 in `.scratch/gitcheck-walkthrough`: with the copy's directory read-only and the copy writable, `GIT_INDEX_FILE=&lt;dir&gt;/idx git add sub/f` failed with `fatal: Unable to create '.../copydir/idx.lock': Permission denied`.
   - Fix: give each stage a private directory under lym's state dir, grant `[read, write]` on that directory, and say so in D7.
2. **MEDIUM, design, `_lym/discussion/decision-record.md:192` (D7 ref-moving reset).** "then updates the index, and for `--hard` the worktree, from the target tree" applies to every mode. A `--soft` reset therefore resets the index, which breaks `--soft`'s purpose of keeping staged changes for a recommit. The common squash, `git reset --soft HEAD~1` then `git commit`, commits the target tree instead of the squashed changes.
   - Evidence: D5 carries the mode (`decision-record.md:131`), and D4 forwards `--soft` (`decision-record.md:87`).
   - Fix: state the host step per mode: `--soft` moves the ref only, `--mixed` also resets the index, and `--hard` also resets the index and the worktree.
3. **MEDIUM, design, `_lym/discussion/decision-record.md:255-257` (D10 `webster-reset`).** The record does not say where the in-tent reset hands off to the broker.
   - `internal/webstercli/reset.go`'s `RunE` takes `websterengine.AcquireStateMutation(c.geom.ScratchDir)` before `PlanReset` and `ResetPairCode`. Per `internal/runplan/state.go:29-39`, that lease blocks until it is free and must never be held across "an unbounded or poll-length wait".
   - If the handoff sits at the write point, the in-tent verb waits for the host run while holding the lease. The host's own `lym webster reset` then blocks on that lease until the exchange cap, and Master's reset fails.
   - Fix: state in D10 that the in-tent branch asks the broker before it takes the lease or any other webster lock, and that it reads and writes no webster state itself.
4. **LOW, consistency, `_lym/discussion/decision-record.md:93-94` with `:75` (D4 toplevel check, D3 inputs).** The shim refuses an effective directory whose toplevel is not "the session's worktree", but no named input gives the shim that path: `LYM_CODE_STORE` is the common dir only. Under a hook's `GIT_DIR` and `GIT_INDEX_FILE`, git takes the cwd as the toplevel, so the shim cannot derive the worktree root from git either.
   - Evidence, probe on git 2.53.0: with the hook's variables set and the cwd at `wt/sub`, `rev-parse --show-toplevel` answered `wt/sub` with an empty prefix, and `git add f` staged `sub/f` under the path `f`.
   - Fix: name the source of the session's worktree root in D3, for example a second variable set beside `LYM_CODE_STORE`. Also state that a hook's git call from a subdirectory is refused by this check.

**Tool calls**
1. A git probe in `.scratch/gitcheck-walkthrough`: toplevel and prefix under the hook's variables from a subdirectory, and `git add` against an index copy in a read-only directory. My context held neither result.
2. A grep for `AcquireStateMutation`'s definition, which also ran `rm -r` on the throwaway repo. The grep returned nothing because the function lives outside `websterengine`.
3. A re-grep that found it in `internal/runplan/state.go` and confirmed the throwaway repo was gone. The manifest had not read the lease's blocking contract.

Throwaway repository created: `.scratch/gitcheck-walkthrough`. It is removed and verified absent.
