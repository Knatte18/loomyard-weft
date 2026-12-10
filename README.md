# Board

Rendered 2026-12-10 09:00 UTC; every age below is as of then.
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

## [P7 Bring tenter into lym: lym confined by tenter, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 13d · Owner `neve`

lym mounts tenter as lym tenter, keeps its config in _tenter/ in Bolt, wraps itself once under tenter, then the network policy and the lyt trial.

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 3d<br>1d | shed, creel, slack, farm |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 1d<br>1h | shuttle, claude |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) | E5 |  | 23h<br>1h | shuttle, config |
| E5 |  | **Mount tenter CLI verbatim as lym tenter**<br>• Bump tenter to its Cobra CLI release and mount its root command as lym tenter, adding no behaviour; waits on that tenter release. | [`lym-tenter-verb`](design-lym-tenter-verb.md) |  |  | 1h<br>1h | cli, shuttle |

## [P0 Root: entries under no project](project-root.md) (13)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render heddle into one Bolt file per target, HEDDLE.md an index** | [`heddle-files-per-target`](design-heddle-files-per-target.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | heddle |
| T2 | **Prune a Sketch raddle store from Bolt once every entry it filed is done** | [`raddle-store-prune`](design-raddle-store-prune.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>1h | board, report |
| T4 | **gatecli task gate under 20 s: farm-rig tests at landing only, shorter injected waits** | [`ts-gatecli-task-gate`](design-ts-gatecli-task-gate.md) | darn · solid | Darn-Write | neve | `A [1]` | 33m<br>25m | gate, farm, testkit |

### Ready (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **loomcli tests: end the pusher in fixtures, one parent push flow, shared hubs for single-seam tests** | [`ts-loomcli-pusher`](design-ts-loomcli-pusher.md) | darn · solid |  | 2 |  | 25m<br>25m | loom, testkit |
| T7 | **cmd/lym guards share one parse and run in parallel** | [`ts-cmdlym-one-parse`](design-ts-cmdlym-one-parse.md) | darn · light |  | 3 |  | 25m<br>25m | cli, testkit |
| T8 | **Tier-0 purity guard still forces a refused RunGit call into tier 1** | [`tier0-refused-rungit`](design-tier0-refused-rungit.md) | darn · docs |  | 4 |  | 35m<br>22m | pattern, gate, git |
| T9 | **Deny unused agent types and drop the git status block in run sessions** | [`setup-context-cu-followup-303c9b`](design-setup-context-cu-followup-303c9b.md) | darn · light |  | 5 |  | 1h<br>21m | claude, shuttle |
| T10 | **Make Weaver the default implementer**<br>• Flip arras.implementer to weaver in the shipped template | [`weaver-default-implementer`](design-weaver-default-implementer.md) | darn · speed |  | 1 |  | 4m<br>4m | loom |
| T11 | **Hold back the held-agent notice while an answerer works on its question** | [`held-notice-during-answerer`](design-held-notice-during-answerer.md) | darn · light |  | 6 |  | 2m<br>2m | loom, creel, dobby |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **loomcli tests fabric-style: few broad flows over shared rigs, decisions at tier0** | [`ts-loomcli-collapse`](design-ts-loomcli-collapse.md) | motif · solid | T5 |  |  | 25m<br>25m | loom, testkit |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3d<br>2d | codex, claude |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Replace heddle per-machine operator layer with one shared layer for every hub** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) |  | 1h<br>1h | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>2d | gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **Shorten the orch role main file, moving rare events to side files**<br>• Count which orch-role sections orchs used last week, then move rare-event sections to role side files and cut repetition. | [`orch-role-trim`](design-orch-role-trim.md) |  | 22h<br>22h | orch, docs |
