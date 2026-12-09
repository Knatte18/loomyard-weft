# P0 Root: entries under no project

Rendered 2026-12-09 09:46 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Push on milestones, and back off per host across the machine**<br>• Fewer GitHub connections: event-driven pushes with a max-age fallback, and one machine-wide backoff per host on network failures | [`push-fewer-connections`](design-push-fewer-connections.md) | darn · solid | Darn-Write | neve | `B [2]` | 2h<br>58m | fabric |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Load the board policy in every role that picks a recipe or profile**<br>• board-policy into triage, board-tidy and raddle skill lists; depends_on rule in the writer and card note-filing lines | [`board-rules-loading`](design-board-rules-loading.md) | darn · light |  | 1 |  | 59m<br>59m | config, stencil, board |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) |  | 28m<br>10m | shuttle, config |
| E3 |  | **Apply the heddle entry moves after the placement change lands** | [`heddle-rules-pla-followup-cade22`](design-heddle-rules-pla-followup-cade22.md) |  | 7m<br>7m | heddle, orch |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 1d<br>1d | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Move every heddle and orch rule to its place, and cut the board policy**<br>• Shipped orch rules into the orch role, repo rules to repo-orch-rules, operator rules to operator-rules; cut lym-board-policy hard | [`heddle-rules-placement`](design-heddle-rules-placement.md) |  | 59m<br>59m | heddle, orch, board, stencil, profiles |
