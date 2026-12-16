```yaml
lens: walkthrough
outcome: reported
```

The walkthrough found one false fact in the Constraints, two medium gaps (the worktree layer in D3, and log reads in D6) and three low ones.

**Decisions walked:**
- **D1** (an outside-tent `lym sandbox cs board list` from a loomyard task strand): admission, then the local runner, then a child in cs's prime with the strand name from the environment. Purpose met.
- **D2** (a tented writer posts a `sandbox` request to loomyard's daemon): the request is placed by the pane, `sandboxhub.Permits` checks the placed name against `cs`, and the host builds argv from the row. Purpose met.
- **D3** (`config shuttle --layer worktree --set tenting=true` run in the prime): admitted by the table, but the prime has no worktree layer. Finding 2.
- **D4** (`config landing --set deploy=…`): Executable is read from `ConfigSpec` and the write is refused before the child runs. Purpose met.
- **D5** (sbone has tenting off; first `board upsert`, then `config shuttle --layer default --set tenting=true`): the upsert is refused and the tenting write is admitted. In the child, the default-layer write goes through `refuseHubWrite`, which calls `hubWriteRefusal`; the sandbox permit lets it pass. Purpose met, but the record's Constraint describing that guard path is wrong. Finding 1.
- **D6** (`records <slug> loom/...`): the records worktree is `<slug>-weft`, and `_lym/` there holds config, discussion, fabric, loom, reviews, shed and usage. Logs, the shuttle prompts and per-run shed state are in `.lym/`, which the row cannot read. Purpose partly met. Finding 3.
- **D7** (`drift defer <slug>` run in the prime): driftcli takes a slug from any worktree. Met. With `loom resume`, the slug goes into `lymcwd.NamedWorktree`, which does not check that the worktree exists. Finding 4.

**Findings:**
1. **MEDIUM — Constraints (second Fact bullet): the claim about the config guard is false.**
   - The record says a per-worktree module's default-layer write in the prime passes no sandbox check.
   - In `internal/configcli/configcli.go`, `dispatch` and the set path call `dirs.refuseHubWrite` for every module at `LayerDefault` and `LayerMachine`, not only hub-wide modules. That calls `hubWriteRefusal`, which reads the strand name and the sandbox permit.
   - So the child's own guard already judges `shuttle --layer default` writes. Fix the fact; D5's route still works.
2. **MEDIUM — D3: `--layer worktree` is admitted for config rows that run only in the prime.**
   - PATTERN-config-layers says the prime has no worktree layer.
   - In configcli the worktree and local layers never call `refuseHubWrite`, so a worktree-layer write is outside the child's sandbox guard. D4's check in the table is then the only guard.
   - `hubreconcile` folds a prime-anchor config file into Bolt, with the prime's value winning.
   - Fix: admit only `--layer default` and `--layer machine`.
3. **MEDIUM — D6: the records row misses where gate output and logs live.**
   - D6's rationale names "gate output and halts", and the row reads only `_lym/`.
   - On a live run (`area-trial-sandboxes-round-3-weft`), `.lym/` holds `logs`, `loom`, `shed` and `shuttle`.
   - Fix: say which `.lym/` subtrees the row reads, or drop gate output from the stated purpose.
4. **LOW — D7: a slug that names no worktree.**
   - `lymcwd.NamedWorktree` "needs neither the worktree nor its records sibling to exist", so a wrong slug reaches the exec as a missing cwd and gives an unclear error.
   - The record should refuse a slug with no worktree before spawning, naming `board list`, as driftcli does.
5. **LOW — D7: the child inherits the daemon's environment whole.**
   - The record does not say the child drops loomyard-hub variables such as `LYM_CODE_STORE` that could point a sandbox verb at the caller's hub.
   - It should state which variables it clears, or that the daemon's environment carries none of them.
6. **LOW — D3 and D7: `loom resume` runs in a sandbox task worktree under a foreign strand name.**
   - The child is untented, so it relaunches through in-process reed on the sandbox's server, not the broker.
   - Purpose met, but the record does not name that the driver strand starts in the sandbox's reed under the sandbox's tent policy.

**Tool calls:**
- grep of driftcli for where `defer` may run; my context lacked driftcli's location rules.
- grep of configcli for its layer guards; my context had only `hubwide.go`, not the dispatch path.
- read of configcli's dispatch and set-layer switches, to confirm which layers call `refuseHubWrite`.
- read of configcli's layer handling and `lymcwd.NamedWorktree`, for the prime's worktree layer and whether a missing worktree is checked.
- listing of the worktree links and `loomcli/doc.go`, to learn where a task's records live and how `loom resume` relaunches.
- listing of a live run's `_lym/` and `.lym/`, for D6's coverage.
