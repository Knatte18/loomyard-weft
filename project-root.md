# P0 Root: entries under no project

Rendered 2026-12-10 10:07 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **loomcli tests fabric-style: few broad flows over shared rigs, decisions at tier0** | [`ts-loomcli-collapse`](design-ts-loomcli-collapse.md) | motif · solid | starting · Worktree-Create | neve |  | 1h<br>1h | loom, testkit |
| T7 | **cmd/lym guards share one parse and run in parallel** | [`ts-cmdlym-one-parse`](design-ts-cmdlym-one-parse.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | cli, testkit |
| T11 | **Hold back the held-agent notice while an answerer works on its question** | [`held-notice-during-answerer`](design-held-notice-during-answerer.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | loom, creel, dobby |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3d<br>2d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Hub-event commits on the board branch get no pusher, so the dobby's 'not yet on origin' notice repeats every 30 minutes** | [`hub-events-commits-unpushed`](design-hub-events-commits-unpushed.md) |  | 41m<br>41m | dobby, board, fabric |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Re-measure gatecli task-gate tier1 at a quiet load** | [`ts-gatecli-task-followup-10b2e5`](design-ts-gatecli-task-followup-10b2e5.md) |  | 47m<br>47m | gate, testkit |
| E4 |  | **Replace heddle per-machine operator layer with one shared layer for every hub** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) |  | 2h<br>28m | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>28m | gate |
