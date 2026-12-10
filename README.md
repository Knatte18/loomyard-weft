# Board

Rendered 2026-12-10 17:49 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **6** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (6)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

lym mounts tenter as lym tenter, keeps its config in _tenter/ in Bolt, wraps itself once under tenter, then the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Run tenter as its own binary around each agent spawn, when it is installed** | [`tenter-wraps-each-agent`](design-tenter-wraps-each-agent.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 5h<br>40m | shuttle, cli |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T1<br>E2<br>E1 |  | 4d<br>20m | shed, creel, slack, farm |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 2d<br>22m | shuttle, claude |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) | T1 |  | 1d<br>22m | shuttle, config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) | T1 |  | 40m<br>20m | shuttle, cli |
| E4 |  | **Restart running LLM sessions under tenter when tenting turns on, and back when it turns off** | [`tenting-restarts-sessions`](design-tenting-restarts-sessions.md) | T1 |  | 17m<br>17m | shuttle, reed |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli remaining tier1 tests as one broad test per family, the rig, a builder-call cap and the package figures** | [`ts-loomcli-families`](design-ts-loomcli-families.md)<br>[Sketch](decision-ts-loomcli-families.md) | darn · light | Describe | neve | `A [1]` | 5h<br>5h | loom, docs |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Merge the hub config layer and P0's config into one** | [`drop-hub-max-runs`](design-drop-hub-max-runs.md) | darn · light |  |  |  | 3h<br>2h | dobby, config, reconcile |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 1h<br>1h |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>8h | gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **Push every commit lym makes in Bolt, and fix the dobby notices about owed pushes and root-driven beams** | [`hub-events-commits-unpushed`](design-hub-events-commits-unpushed.md) |  | 8h<br>46m | dobby, board, pawl, reconcile |
