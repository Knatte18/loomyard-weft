```yaml
lens: walkthrough
outcome: reported
```

Lens walkthrough: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**Decisions walked**

- **D1**: a tented Claude session runs `git status`. The tent env puts the shim dir first on PATH, and the Bash env file puts the shim dir ahead of `LYM_BIN`'s dir. The script execs `lym gitshim status`. **Purpose met.**
- **D2**: inside the tent, `gitexec` runs `rev-parse`. One resolver skips the shim dir and finds the real git. **Purpose met.**
- **D3**: `git -C .scratch/x commit -m m`. The common-dir read differs from the code store, so the commit passes through. **Purpose met.**
- **D4, plain commit**: `git commit -m m` with a repo `pre-commit` hook that re-stages with `git add`. **Purpose broken** (F1).
- **D4, `commit -am`**: `git commit -am m` with an edited tracked file and a `pre-commit` lint. **Purpose broken** (F2).
- **D4, `commit-msg` hook**: a hook that appends a trailer to the message file. **Purpose not met**: the flow has no message file (F3).
- **D5/D7, stage**: `git add f`. The typed stage runs host `git add -- f`, the object is written and the index updated. **Purpose met.**
- **D5/D7, `commit -a`**: `git commit -am m`. The typed commit carries `all`, but D7's host steps contain no `-a` stage. **Purpose broken** (F2).
- **D6/D7, reset**: `git reset --hard` with no commit after `git checkout --detach` (which passes through). The shim resolves target = HEAD, and D6's HEAD rule refuses, so the agent cannot discard worktree changes with its usual form. **Partly met** (F5).
- **D7, commit after a merge**: commit with `MERGE_HEAD` set. D6 refuses while a merge is in progress. **Purpose broken for merge tasks** (F4).
- **D8**: the real git by full path runs `git add`. The objects write is denied; pinned in the handler's `.scratch/hookenv` probe ("insufficient permission for adding an object"). **Purpose met.**
- **D9**: a start under the old approved policy finds `refs` writable and refuses. **Purpose met.**
- **D10, merge task**: the darn writer of a merge task follows its task body (`lym fabric merge-in`, `merge-stage`, `merge --continue`). D10 refuses those verbs in a tent. **Purpose broken** (F4).
- **D10, webster Master**: tented Master runs `lym webster reset --to report-head` (Master's stencil, line 197). That reaches `fabricengine.ResetPairCode` → `resetHardTo` in-process on the code store, which fails on D8's grants. **Purpose broken** (F6).
- **D11**: a board note is filed. **Purpose met.**

**Findings**

**F1 — BLOCKING, design, D4 (`decision-record.md:86`, and the refusal rule at `:81`)**
- Summary: a `pre-commit` hook that runs `git add` is refused by the shim's own rule, so a repo's re-staging hooks break.
- D4 says the shim runs the gating hooks "as git would". git 2.53.0 runs `pre-commit` and `commit-msg` with `GIT_DIR` and `GIT_INDEX_FILE` set. I observed this in the handler's `.scratch/hookenv` probe: the pre-commit env shows `GIT_DIR=…/worktrees/wt` and `GIT_INDEX_FILE=…/worktrees/wt/index`.
- D4 refuses any forwarded subcommand run with those variables set.
- The record never states which env the shim gives hooks, or how a hook's index change reaches the host commit.
- Fix: state the hook environment the shim sets. Either set no location variables, or exempt a hook's `add` with matching values. Pin the git behaviour with the observed output.

**F2 — BLOCKING, design, D4 + D7 (`decision-record.md:77`, `:86`, `:148`)**
- Summary: `commit -a` is not carried end to end, and its hooks check the wrong index.
- D5's commit carries an `all` switch, but D7's commit steps only write a tree from the worktree's index. No step stages the tracked changes, so the commit omits them.
- Separately, git runs `pre-commit` for `commit -a` against a temporary index that already holds the `-a` changes. Pinned in `.scratch/gitcheck-walkthrough` on git 2.53.0: `INDEX=…/.git/index.lock`, `staged: f`, while the plain index had nothing staged.
- The shim runs hooks in the tent before forwarding, and it cannot build that index, because staging writes objects the tent cannot write. The hooks therefore check the pre-`-a` index.
- Fix: D7 names the host-side `-a` stage (`add -u` in the worktree). D4 states the hook order for `-a`, for example a brokered stage first, then the hooks, then the commit, or refuses `-a` with the add-then-commit way forward.

**F3 — MEDIUM, design, D4 (`decision-record.md:85-86`)**
- Summary: no message file exists for `commit-msg`, and no path back to the host is stated.
- git hands `commit-msg` a file path (`…/worktrees/wt/COMMIT_EDITMSG`, observed in `.scratch/hookenv`), and a hook may rewrite it.
- The shim sends the message text it read. The record does not say the shim writes the text to a file for the hook and sends what the hook left.
- `prepare-commit-msg`, which can also fail a commit, is not classed in either list.

**F4 — BLOCKING, design, D10 + D6 (`decision-record.md:182-184`, `:128`; evidence `internal/beamcli/mergeparent.go:154-155`, `internal/fabriccli/doc.go` Merge section)**
- Summary: merge tasks can no longer be done inside a tent.
- The merge task's darn writer is instructed to run `lym fabric merge-in`, `merge-stage` and `merge --continue` in its worktree.
- D10 refuses those verbs inside a tent. A plain `git commit` concluding the merge is refused by D6's in-progress rule, and D7 would drop `MERGE_HEAD` anyway.
- The record neither routes this flow nor declares it out of scope.

**F5 — LOW, design, D6 (`decision-record.md:128`, `:133`)**
- Summary: `git reset --hard` with no commit, the commonest reset in the transcripts, is refused on a detached HEAD.
- It moves no ref to a new value, yet the HEAD rule applies because it counts as a ref-moving reset. A detached HEAD after the pass-through `checkout --detach` therefore cannot discard changes.
- The record does not say whether a reset to the current tip is ref-moving.

**F6 — BLOCKING, design, D10 (`decision-record.md:182-183`; evidence `contracts/stencils/webster/webster-template-master.md:197-199`, `internal/webstercli/doc.go` Reset section, `internal/fabricengine/destroy.go` `ResetPairCode` → `resetHardTo`)**
- Summary: D10's claim that no in-tent lym verb writes the code store is false.
- Tented webster Master runs `lym webster reset --to report-head`, which resets the code store in-process. After D8 it fails partway, and D10 neither refuses it nor routes it.
- The support log's exploration fact (line 18) records no evidence for the claim.

Tool calls:
1. Throwaway repo `.scratch/gitcheck-walkthrough`, to pin what `pre-commit` sees during `commit -a` on git 2.53.0; my context had the plain-commit env only. I created it and removed it with `rm -r` in the same call.
