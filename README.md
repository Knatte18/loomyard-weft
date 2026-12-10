# Board

Rendered 2026-12-10 07:49 UTC; every age below is as of then.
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
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E2 |  | 1d<br>6m | shuttle, claude |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) | E5 |  | 22h<br>14m | shuttle, config |
| E5 |  | **Mount tenter CLI verbatim as lym tenter**<br>• Bump tenter to its Cobra CLI release and mount its root command as lym tenter, adding no behaviour; waits on that tenter release. | [`lym-tenter-verb`](design-lym-tenter-verb.md) |  |  | 15m<br>4m | cli, shuttle |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch whole system prompt into a file in Bolt**<br>• lym renders the orch prompt (role, glossary, orch-prompt heddle entries) beside HEDDLE.md in Bolt, for the operator to read. | [`orch-prompt-in-bolt`](design-orch-prompt-in-bolt.md) | darn · light | halted · Code-Bouncer | neve | `A [1]` | 20h<br>20h | orch, heddle |
| T4 | **Deep analysis of why gatecli, loomcli and cmd/lym tests stay slow**<br>• Research only: where the time goes, why earlier cuts failed, and a fabric-style redesign per package<br>• `darn: writer fable[high]` | [`test-speed-deep-analysis`](design-test-speed-deep-analysis.md) | darn · research | Darn-Write | neve | `A [1]` | 6m<br>6m | gate, loom, testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Tier-0 purity guard flags gitexec.RunGit as a raw gitexec.Run substring** | [`purity-guard-matches-runget`](design-purity-guard-matches-runget.md) | darn · light |  | 1 |  | 20h<br>20h | gate, testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Shorten the orch role main file, moving rare events to side files**<br>• Count which orch-role sections orchs used last week, then move rare-event sections to role side files and cut repetition. | [`orch-role-trim`](design-orch-role-trim.md) | darn · solid | T1 |  |  | 20h<br>20h | orch, docs |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3d<br>2d | codex, claude |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Check ranks 3 and 9 of the setup-context study in one launch** | [`setup-context-cu-followup-303c9b`](design-setup-context-cu-followup-303c9b.md) |  |  | 22m<br>22m | claude, shuttle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 2d<br>2d | gate |
| E7 |  | **Render heddle into one Bolt file per target, HEDDLE.md an index** | [`heddle-files-per-target`](design-heddle-files-per-target.md) | T1 |  | 2m<br>2m | heddle |

### Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Cut a run session setup context per the setup-context study**<br>• Make the setup-context study ranked cuts 2-4 and 6-12, keeping the one-tool-set rule. | [`setup-context-cuts`](design-setup-context-cuts.md) |  | 21h<br>21h | shuttle, stencil, heddle, burler, claude |
| E4 | **Decide whether run worktrees drop the nicknames heddle entry** | [`setup-context-cu-followup-3e965b`](design-setup-context-cu-followup-3e965b.md) |  | 22m<br>22m | heddle |
