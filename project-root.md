# P0 Root: entries under no project

Rendered 2026-12-11 09:57 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) | darn · research | starting · Worktree-Create | neve |  | 17h<br>1m |  |
| T5 | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) | darn · light | starting · Worktree-Create | neve |  | 2h<br>1m | fabric, loom |
| T12 | **Bug hunt: fabric, the board and pushes** | [`bug-hunt-fabric`](design-bug-hunt-fabric.md) | darn · research | Darn-Write | neve | `A [1]` | 1m<br>1m | fabric, board |
| T13 | **Bug hunt: the run engine** | [`bug-hunt-runs`](design-bug-hunt-runs.md) | darn · research | starting · Worktree-Create | neve |  | 1m<br>1m | batten, loom, shed |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Bug hunt: sessions, mail and the dobby** | [`bug-hunt-sessions`](design-bug-hunt-sessions.md) | darn · research |  | 2 |  | 1m<br>1m | reed, shuttle, creel, dobby |
| T15 | **Bug hunt: the gate and the farm** | [`bug-hunt-gate`](design-bug-hunt-gate.md) | darn · research |  | 3 |  | 1m<br>1m | gate, farm |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>1d | gate |
