# P0 Root: entries under no project

Rendered 2026-12-11 09:12 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Run watch posts halted for a run at Code-Bouncer that is running** | [`run-watch-halted-while-running`](design-run-watch-halted-while-running.md) | darn · light | starting · Open-Window | neve |  | 12m<br>1m | dobby |
| T4 | **Ship all four board types, bug, enhancement, feature and research, with a new hub** | [`new-board-no-feature-type`](design-new-board-no-feature-type.md) | darn · speed | starting · Worktree-Create | neve |  | 1h<br>1m | board |
| T12 | **A fresh TypeScript task worktree has no node_modules, so npx fetches strangers** | [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | gate, shuttle |
| T13 | **A fresh clone warns that the build changed what the new hub config means** | [`fresh-hub-reconcile-notice`](design-fresh-hub-reconcile-notice.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | config, fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Exit note on the fresh restart after a late resume refusal** | [`orch-exit-resume-followup-299ff4`](design-orch-exit-resume-followup-299ff4.md) | darn · light |  | 1 |  | 55m<br>1m | orch |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 17h<br>16h |  |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>23h | gate |
| E11 |  | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) |  | 1h<br>1h | fabric, loom |
