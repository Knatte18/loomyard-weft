# P0 Root: entries under no project

Rendered 2026-12-09 09:10 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Heddle: an operator layer, conditions on entries, and the placement rules**<br>• Add an operator heddle layer and per-entry render conditions, and document where each kind of instruction lives | [`heddle-operator-layer`](design-heddle-operator-layer.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 46m<br>23m | heddle, docs |
| T6 | **Bench lean arras against darn on cost and blind-judged quality**<br>• Two landed tasks re-run as darn (Opus writer) and lean arras (one-shot Opus plan, Sonnet Weaver), perch off, quality judged blind | [`lean-arras-vs-darn-bench`](design-lean-arras-vs-darn-bench.md) | darn · research | Darn-Write | neve | `B [2]` | 1h<br>1h | weaver, loom |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Push on milestones, and back off per host across the machine**<br>• Fewer GitHub connections: event-driven pushes with a max-age fallback, and one machine-wide backoff per host on network failures | [`push-fewer-connections`](design-push-fewer-connections.md) | darn · solid |  | 1 |  | 1h<br>22m | fabric |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Move every heddle and orch rule to its place, and cut the board policy**<br>• Shipped orch rules into the orch role, repo rules to repo-orch-rules, operator rules to operator-rules; cut lym-board-policy hard | [`heddle-rules-placement`](design-heddle-rules-placement.md) | darn · solid | T1 |  |  | 23m<br>23m | heddle, orch, board, stencil, profiles |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Load the board policy in every role that picks a recipe or profile**<br>• board-policy into triage, board-tidy and raddle skill lists; depends_on rule in the writer and card note-filing lines | [`board-rules-loading`](design-board-rules-loading.md) | darn · light | T2 |  |  | 23m<br>23m | config, stencil, board |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 1d<br>1d | gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **Give forks their parent's cache lifetime, so the first fork stops missing**<br>• Set the subagent cache TTL to the role's own lifetime instead of a constant 1h; about $678 a week | [`fork-cache-ttl-fix`](design-fork-cache-ttl-fix.md) |  | 22m<br>22m | claude, shuttle |
