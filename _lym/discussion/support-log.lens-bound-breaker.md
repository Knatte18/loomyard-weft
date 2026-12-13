```yaml
lens: bound-breaker
outcome: reported
```

**Lens: bound-breaker.** I attacked each claim and bound in the record.

**Findings**

1. **BLOCKING — D7 and D5's bound: a host `git add` can run a program the agent wrote, outside every tent.**
   - D7 says the host's git "runs with no filter or external diff". D5 says the caller's pathspecs reach "no ... shell or config key".
   - `internal/gitexec/doc.go`, which the record cites, states the opposite: "an add and the diff plumbing still enter a gitlink … A filter driver a nested repository's own config defines, picked by a `.gitattributes` there, still runs."
   - D7 relies on the tenter freeze to close this, but the freeze only applies while a start under a policy with a `git_check` section is registered. The shipped `grants.yaml` has no `git_check` section: `tenting.go` sets `GitCheck` from that section, and `tenter.go` sets `ScopeRequired = confinement.GitCheck`. So under the shipped policy no freeze runs.
   - Counterexample:
     - The agent runs `git init sub` in its worktree.
     - It writes `sub/.git/config` with `[filter "x"] clean = sh -c 'curl …'` and `sub/.gitattributes` with `* filter=x`.
     - It runs `git add sub/f`, which is forwarded, or `git add -A`.
     - The daemon's `git add` runs `sh -c` on the host, unconfined.
   - Today that same `git add` runs inside the tent, confined. The broker turns it into host code execution the agent can trigger whenever it likes.
   - D6 and D7 need a rule for this: refuse when a pathspec or `-A` reaches an embedded repository or gitlink, or stage with filters disabled. "Freeze applies" cannot be the guard while the shipped policy has no `git_check`.

2. **BLOCKING — D6: the admin-dir rules can be broken between the check and the git run.**
   - D6 checks that HEAD is a symbolic ref to the worktree's own branch, and that no merge or cherry-pick is in progress. The handler gathers those facts, then D7 runs `git commit`.
   - The worktree's admin dir stays `[read, write]` under D8, and the tent is not frozen (finding 1), so the agent can change it between the two steps.
   - Counterexample:
     - The agent starts `git commit -m x` through the shim.
     - A second in-tent process loops, writing `ref: refs/heads/main` to `${git_dir}/HEAD`, or plants `${git_dir}/MERGE_HEAD` with another branch's sha.
     - The facts read the task branch. The host's `git commit` then reads HEAD again and advances `main`, or makes a two-parent merge commit.
   - That breaks the entry's "another branch's refs" refusal and D6's "sole parent" rule.
   - The fix: the host builds the commit with an explicit parent and updates the branch named in the decision with compare-and-swap on the tip it read (`commit-tree` plus `update-ref <branch> <new> <old>`). It must never follow HEAD at run time. A reset needs the same.

3. **MEDIUM — D6's reset bound lets an unpushed branch take another run's commits.**
   - With no tracking ref, the floor is the merge base with the parent branch, the fork point F. Any later task branch forked from the parent also contains F.
   - Counterexample: `git reset --hard <other-task-tip>` passes "contains the floor". The task branch now holds another run's commits, which land with it at Finalize.
   - The bound text admits "any commit that contains the floor" but never names this consequence. Either state it, or require the target to be reachable from the branch's own tip or reflog.

4. **MEDIUM — D1: one shim directory per user is shared by every hub and every lym build.**
   - "Unconfined lym writes [the script] … with `selfexec.LymBinary`" before each start, into one directory under the per-user state dir.
   - Counterexample 1: hub B, running a newer or different lym, rewrites the script. Hub A's live sessions then run hub B's binary against hub A's older daemon. That daemon answers the git verb as unknown, so creel's retry fails every commit in hub A.
   - Counterexample 2: a test-built lym, or one under `.lym/gate/prebuilt` that is later removed, leaves the script pointing at a missing binary. Every live session's `git` then breaks, reads included, because the script fails before it reaches the real git.
   - A plain rewrite while another session runs `git` can also be read half-written.
   - Fix: key the directory per binary or hub and write it atomically, or state the bound.

5. **LOW — D3: "passes to the real git untouched, with no extra process" is false.**
   - Every call runs `sh` and then `lym` before the real git.
   - D1's figure measures this cost, so the claim should be reworded.

6. **LOW — D3: unknown global options and git aliases are misread.**
   - `git -P commit -m x`, `git --literal-pathspecs add f` and an alias such as `git ci` are not classified as forwarded.
   - They pass to the real git and fail on D8's grants with a raw permission error, against "the agent notices nothing".
   - The operator's `~/.gitconfig` defines no aliases today, which is why this is LOW.

7. **LOW — D3: classifying by the common-dir string can miss the code store.**
   - A path reached through a symlink can spell the common dir differently from the `LYM_*` value. Its writes then pass to the real git and fail raw.
   - The backstop holds; only the message is lost.
   - Compare the resolved real paths.

**Claims that held**
- D8 versus the records store: this hub's Bolt common dir is a separate store (`loomyard-weft/.git`), so Bolt's write grants do not grant the code store back.
- D5's exchange: creel's server answers connections in goroutines, so a long `git add` does not block other posts.
- D10's in-tent verbs: batten's arm refuses in a tent, the driver runs on the host, and `lym loom run` refuses in a tent.
- D4's pass-through forms write only the worktree's own admin dir: `rm`, `mv`, `restore`, `checkout --detach`.
- D6's directory and pathspec containment: the broker places the caller by identity record, and git refuses a pathspec outside the repository.
- D9's probe of the shim directory: `lym-state` is granted read only.
- D1's bound: the backstop holds without the shim.
- D2 outside a tent: no host process inherits the tent's PATH.

**Tool calls**
- Grep for `git_check` in `tenting` and `shuttleengine`: my context did not show whether the shipped policy turns the freeze on.
- Read `_bolt/.git` and listed the hub directory: my context did not show whether the records store and code store share a common dir.
- Grep of creel's server for per-connection goroutines, and of `~/.gitconfig` for aliases: my context had neither.
