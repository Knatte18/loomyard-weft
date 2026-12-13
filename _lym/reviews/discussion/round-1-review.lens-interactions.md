```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. Check each pair of the record's decisions that act on the same state, and check every acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D4 hooks run in the tent × D4 refusal of forwarded subcommands with location variables set: broken (F2)
- D4 hooks × D5/D7 `commit -a` (when staging happens, relative to `pre-commit`): broken (F2)
- D4 `--allow-empty` × D7 plumbing commit (`commit-tree`) × D5 timeout retry: broken (F3)
- D4 refuses `merge` × D6 refuses a commit while a merge is in progress × D7 ignores `MERGE_HEAD` × D10 refuses `lym fabric` writes: broken (F1)
- D6 in-progress rule × the D7 acceptance criterion on a planted `MERGE_HEAD`: broken (F5)
- D1 `lym gitshim` pass-through and D4 repository hooks × the `PATTERN-gitrepo-client-boundary` constraint: broken (F4)
- D9 rationale (tenting is on only for `lyt`) × the figure criterion (a tented worktree of the run's own hub) × D8 (approval in `_tenter/`): broken (F6)
- Figure criterion × D1 pass-through: broken (F6, no proof that `rev-parse` reaches the shim)
- Constraint `PATTERN-strand-broker` × the declared `PATTERN-strand-broker` change: broken (F7)
- D7 ref-moving reset (swap first, then index and worktree) × D7's "nothing changed" claim: broken (F8)
- D6 floor and reflog × D8 dropped `refs`/`logs` grants: held (the D6 bound ties them; D9 refuses an old policy)
- D6 own branch from lym's records × D7 compare-and-swap on that tip when HEAD is flipped mid-request: held (only the own ref moves)
- D3 routing by resolved common dir × D4 `-C` into another checkout of the code store × D6 acting in the caller's worktree: held
- D3 × records worktree and Bolt (another common dir passes through) × Scope Out of the records store: held
- D1 shim directory under lym's state dir × D9 probe × the existing `tentGuards` probe of `userStateDir`: held (D9's addition is redundant; `tentGuards` already probes `userStateDir`, `internal/shuttleengine/tenterreach.go:82`)
- D1 code runs without the shim × D2 resolver × D8 grants for code runs: held
- D2 `gitexec` bypasses the shim × D10 (no in-tent lym verb writes the code store) × D8: held only if D10's claim is true (see F1)
- D1 Claude env-file PATH order × the `tentaccount.go` environment: held as stated
- D11 × Scope Out (records store): held
- D4 `checkout --detach` passes through × D6 detached-HEAD refusal: held. The agent's detach-then-commit flow is refused until it switches back to its branch, which D4's pass-through allows.

**Findings**

F1 — BLOCKING, design. Location: `_lym/discussion/decision-record.md` D10, together with D4, D6 and D7.
Summary: once these decisions apply, no path is left for a tented session to conclude a merge, yet D10 claims no in-tent verb writes the code store.
- D10 refuses `lym fabric merge-in`, `merge-stage` and `merge --continue` inside a tent. D4 refuses `git merge`. D6 refuses a commit while a merge is in progress. D7 makes a one-parent commit even when `MERGE_HEAD` is present.
- A merge task's darn writer runs exactly those fabric verbs in its own worktree (`internal/fabriccli/doc.go`, Merge section).
- The verbs are in the body `mergeParentBody` gives that writer (`internal/beamcli/mergeparent.go`, `mergeParentBody`).
- The LLM driver's repair guide names `lym fabric remove`/`reconcile`/`cleanup`/`merge-in` and a raw `git -C <repo> branch -D` (`contracts/stencils/shed/shed-template-driver-guide.md:22-44`). D10 and D4 refuse all of these in a tent.
- Fix: the record must state how a tented merge is concluded: a brokered merge-conclude operation, routing these fabric verbs through the broker, or naming merge tasks and the driver's repairs out of scope with the loss stated. D10's claim must be corrected.

F2 — MEDIUM, design. Location: decision record D4 (hooks bullet), with D5 and D7.
Summary: D4 has the shim run `pre-commit` before forwarding, but its own rules break that.
- Observed on git 2.53.0 in a throwaway repository: git runs `pre-commit` with `GIT_INDEX_FILE` set.
  - A plain commit gets `GIT_INDEX_FILE=.git/index`.
  - `commit -a` gets the to-be-committed `index.lock`.
- If the shim gives hooks git's environment, a hook that runs `git add` is refused under D4's own rule against forwarded subcommands run with `GIT_INDEX_FILE` set.
- If the shim does not, the hook runs in an environment unlike git's.
- For `-am`, D5 sends the all switch and the host stages afterwards, so `pre-commit` checks the index before `-a` staging, not the content committed.
- Unstated: how a `commit-msg` edit to the message file reaches the text the shim sends, and that `prepare-commit-msg` is not run.
- Fix: state the hook environment, the order of `-a` staging and the hook, how the message is read back after `commit-msg`, and that `prepare-commit-msg` does not run. Each git fact needs its observed result and pin.

F3 — MEDIUM, design. Location: decision record D7 (commit bullet), with D4 `--allow-empty` and the D5 timeout message.
Summary: D7 builds the commit with plumbing, which never refuses an empty commit, so `--allow-empty` is meaningless and a retry after a commit that landed adds a duplicate.
- Observed on git 2.53.0: `git commit-tree $(git write-tree) -p HEAD -m dup` with an unchanged index made commit `419649910a51…` with no complaint.
- D5 tells the agent that an exchange past the cap "may have landed", then to check and retry. A retried `git commit -m` then lands an empty duplicate on the own branch.
- D7's commit bullet also never says what the D5 `all` switch does on the host.
- Fix: D7 refuses a commit whose tree equals the parent's tree unless allow-empty is set, and states how `all` stages tracked changes before the tree is written.

F4 — BLOCKING, consistency. Location: decision record D1/D4 against Constraints `PATTERN-gitrepo-client-boundary`.
Summary: the record departs from the listed rule without citing it.
- The rule's overview line reads: "Running git or writing remote-tracking refs: via `gitexec`/`gitrepo`, raw only if pinned; lym's hooks only, no repo programs".
- `lym gitshim` is lym code that spawns real git outside `gitexec` for pass-through and for D3's common-dir read. It must not take `gitexec`'s forced hooks path and overrides.
- D4 has that same lym code run the repository's own `pre-commit` and `commit-msg` hooks.
- The record's Constraints bullet for this entry mentions only `add -f`.
- Fix: cite the departure and its bound (the spawns run confined inside the tent), and either have the shim's spawns pinned as `//gitexec:raw` sites or declare a `PATTERN-gitrepo-client-boundary` change.

F5 — LOW, consistency. Location: decision record Acceptance criteria, the host-execution bullet.
Summary: the criterion "a commit with a planted `MERGE_HEAD` makes a one-parent commit" conflicts with D6, which refuses a commit while a merge is in progress.
- With D6 in force, a `MERGE_HEAD` present at check time is refused, so the criterion can hold only for a plant made between the facts and the run.
- Fix: say the `MERGE_HEAD` is planted after the facts are read.

F6 — MEDIUM, design. Location: decision record Acceptance criteria, the Figure bullet, against the D9 rationale and D8.
Summary: the figure may not be measurable by this run, and the measurement lacks proof that it reaches the changed path.
- The bullet measures in "a tented task worktree of the run's own hub". D9's rationale says tenting is on only for `lyt`.
- The measurement also needs the new policy approved in `_tenter/` (D8, Open risks), which no lym program writes.
- The commit figure has its proof (the daemon's log line). The pass-through `git rev-parse HEAD` figure names no evidence that the shim ran, such as PATH resolution or a log line.
- Fix: name a hub and worktree where tenting is on and the policy is approved, or state who sets that up. Add proof that the pass-through command runs through the shim.

F7 — LOW, consistency. Location: decision record Constraints, the first bullet (`PATTERN-strand-broker`).
Summary: the bullet says the declared entry change "states" that D5's request carries caller text, but it does not.
- The declared text only narrows the ban: "strand requests carry no caller text, keys or command line". It says nothing about the git request carrying a message and pathspecs.
- The detail can go in the background file; the bullet should say so instead of claiming the entry states it.

F8 — LOW, design. Location: decision record D7, the ref-moving reset bullet.
Summary: the reset moves the own branch by compare-and-swap first, then updates the index and, for `--hard`, the worktree.
- A failure after the swap leaves the ref moved while the index and worktree are stale.
- That contradicts "the operation answers non-zero with nothing changed", which D7 states only for a failed swap.
- Fix: state the failure answer after a swap that succeeded, naming `git status` and the way back.

**Tool calls**
1. Ran git 2.53.0 in the throwaway repository `.scratch/gitcheck-interactions` to pin two facts the context lacked: the hook environment git sets for `pre-commit`, and `commit-tree`'s handling of an empty commit. The repository was created and then removed with `rm -r`.
