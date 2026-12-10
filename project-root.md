# P0 Root: entries under no project

Rendered 2026-12-10 12:04 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **loomcli queued Finalize tests as four flows over registered templates, their rules at tier0 in landingshed** | [`ts-loomcli-queue-flows`](design-ts-loomcli-queue-flows.md)<br>[Sketch](decision-ts-loomcli-queue-flows.md) | darn · solid | starting · Worktree-Create | neve |  | 0m<br>0m | loom, landing, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **loomcli parent push flows split in parallel, owed-tip and failed-push rules to runpusher, hub-tested rules to loomcore** | [`ts-loomcli-parent-push`](design-ts-loomcli-parent-push.md)<br>[Sketch](decision-ts-loomcli-parent-push.md) | darn · light | T2 |  |  | 0m<br>0m | loom, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli remaining tier1 tests as one broad test per family, the rig, a builder-call cap and the package figures** | [`ts-loomcli-families`](design-ts-loomcli-families.md)<br>[Sketch](decision-ts-loomcli-families.md) | darn · light | T3 |  |  | 0m<br>0m | loom, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>2d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Hub-event commits on the board branch get no pusher, so the dobby's 'not yet on origin' notice repeats every 30 minutes** | [`hub-events-commits-unpushed`](design-hub-events-commits-unpushed.md) |  | 2h<br>2h | dobby, board, fabric |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Re-measure gatecli task-gate tier1 at a quiet load** | [`ts-gatecli-task-followup-10b2e5`](design-ts-gatecli-task-followup-10b2e5.md) |  | 2h<br>2h | gate, testkit |
| E4 |  | **Ship the general orch rules in lym and drop the per-machine heddle layer** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) |  | 4h<br>1h | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>2h | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **loomcli tests fabric-style: few broad flows over shared rigs, decisions at tier0** | [`ts-loomcli-collapse`](design-ts-loomcli-collapse.md)<br>[Sketch](decision-ts-loomcli-collapse.md) |  | 3h<br>1h | loom, testkit |
