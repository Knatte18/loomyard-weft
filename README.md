# Board

Rendered 2026-12-09 08:47 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **3** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 A closed area per hub: lym confined by tenter, its supervisor outside](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 12d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 2d<br>20h | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 23h<br>1h | shuttle, claude |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Heddle: an operator layer, conditions on entries, and the placement rules**<br>• Add an operator heddle layer and per-entry render conditions, and document where each kind of instruction lives | [`heddle-operator-layer`](design-heddle-operator-layer.md) | darn · solid | Darn-Write | neve | `B [2]` | 24m<br>1m | heddle, docs |
| T4 | **Give forks their parent's cache lifetime, so the first fork stops missing**<br>• Set the subagent cache TTL to the role's own lifetime instead of a constant 1h; about $678 a week | [`fork-cache-ttl-fix`](design-fork-cache-ttl-fix.md) | darn · solid | starting · Worktree-Create | neve |  | 0m<br>0m | claude, shuttle |
| T6 | **Bench lean arras against darn on cost and blind-judged quality**<br>• Two landed tasks re-run as darn (Opus writer) and lean arras (one-shot Opus plan, Sonnet Weaver), perch off, quality judged blind | [`lean-arras-vs-darn-bench`](design-lean-arras-vs-darn-bench.md) | darn · research | Darn-Write | neve | `B [2]` | 39m<br>39m | weaver, loom |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Move every heddle and orch rule to its place, and cut the board policy**<br>• Shipped orch rules into the orch role, repo rules to repo-orch-rules, operator rules to operator-rules; cut lym-board-policy hard | [`heddle-rules-placement`](design-heddle-rules-placement.md) | darn · solid | T1 |  |  | 1m<br>1m | heddle, orch, board, stencil, profiles |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Load the board policy in every role that picks a recipe or profile**<br>• board-policy into triage, board-tidy and raddle skill lists; depends_on rule in the writer and card note-filing lines | [`board-rules-loading`](design-board-rules-loading.md) | darn · light | T2 |  |  | 1m<br>0m | config, stencil, board |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Push on milestones with a max-age fallback**<br>• Push a hub round when a row ends, a run lands or stops, or the board changes, and at the latest every ~10 min, instead of on a timer | [`push-on-milestones`](design-push-on-milestones.md) |  | 1h<br>1h | fabric |
| E4 |  | **Machine-wide backoff per host on network failures**<br>• A connection reset or timeout against a host makes every pusher and git call on the machine to that host wait, starting ~2 min and doubling | [`push-host-backoff`](design-push-host-backoff.md) |  | 1h<br>1h | fabric |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 1d<br>1d | gate |
