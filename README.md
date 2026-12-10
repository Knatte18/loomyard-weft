# Board

Rendered 2026-12-10 12:37 UTC; every age below is as of then.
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

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

lym mounts tenter as lym tenter, keeps its config in _tenter/ in Bolt, wraps itself once under tenter, then the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Mount tenter CLI verbatim as lym tenter**<br>• Bump tenter to its Cobra CLI release and mount its root command as lym tenter, adding no behaviour; waits on that tenter release. | [`lym-tenter-verb`](design-lym-tenter-verb.md) | darn · light | Code-Bouncer | neve | `A [1]` | 5h<br>20m | cli, shuttle |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 3d<br>2d | shed, creel, slack, farm |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 2d<br>4h | shuttle, claude |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) | T1 |  | 1d<br>5h | shuttle, config |

## [P0 Root: entries under no project](project-root.md) (10)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **loomcli queued Finalize tests as four flows over registered templates, their rules at tier0 in landingshed** | [`ts-loomcli-queue-flows`](design-ts-loomcli-queue-flows.md)<br>[Sketch](decision-ts-loomcli-queue-flows.md) | darn · solid | Darn-Write | neve | `B [2]` | 33m<br>33m | loom, landing, docs |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Board pusher holds its lock and never pushes; board sync leaves the owed age standing** | [`board-pusher-never-pushes`](design-board-pusher-never-pushes.md) | darn · solid |  | 1 |  | 6m<br>6m | loom, board, fabric |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **loomcli parent push flows split in parallel, owed-tip and failed-push rules to runpusher, hub-tested rules to loomcore** | [`ts-loomcli-parent-push`](design-ts-loomcli-parent-push.md)<br>[Sketch](decision-ts-loomcli-parent-push.md) | darn · light | T2 |  |  | 33m<br>33m | loom, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli remaining tier1 tests as one broad test per family, the rig, a builder-call cap and the package figures** | [`ts-loomcli-families`](design-ts-loomcli-families.md)<br>[Sketch](decision-ts-loomcli-families.md) | darn · light | T3 |  |  | 33m<br>33m | loom, docs |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>2d | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Hub-event commits on the board branch get no pusher, so the dobby's 'not yet on origin' notice repeats every 30 minutes** | [`hub-events-commits-unpushed`](design-hub-events-commits-unpushed.md) |  | 3h<br>3h | dobby, board, fabric |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Re-measure gatecli task-gate tier1 at a quiet load** | [`ts-gatecli-task-followup-10b2e5`](design-ts-gatecli-task-followup-10b2e5.md) |  | 3h<br>3h | gate, testkit |
| E4 |  | **Ship the general orch rules in lym and drop the per-machine heddle layer** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) |  | 4h<br>2h | heddle |
| E5 |  | **Act on the Code perch study: cheaper or no Code perch per recipe** | [`perch-cost-followup`](design-perch-cost-followup.md) |  | 13m<br>13m | loom |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>2h | gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Study what the Code perch finds on plan-reviewed arras runs**<br>• Can Code-Review be dropped for arras runs whose plan was reviewed | [`arras-code-perch-yield`](design-arras-code-perch-yield.md) |  | 16m<br>16m | loom |
