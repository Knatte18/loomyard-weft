# Board

Rendered 2026-12-09 10:38 UTC; every age below is as of then.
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
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 2d<br>22h | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 1d<br>3h | shuttle, claude |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Cut a run session setup context per the setup-context study**<br>• Make the setup-context study ranked cuts 2-4 and 6-12, keeping the one-tool-set rule. | [`setup-context-cuts`](design-setup-context-cuts.md) | darn · solid | Darn-Write | neve | `B [2]` | 11m<br>11m | shuttle, stencil, heddle, burler, claude |
| T5 | **Push on milestones, and back off per host across the machine**<br>• Fewer GitHub connections: event-driven pushes with a max-age fallback, and one machine-wide backoff per host on network failures | [`push-fewer-connections`](design-push-fewer-connections.md) | darn · solid | landing · Finalize | neve | `B [2]` | 3h<br>1h | fabric |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) |  | 1h<br>7m | shuttle, config |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 1d<br>1d | gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Shrink the fix-code lens fan from four lenses to three**<br>• Merge fix-affected-set into a Code-Review-only fix-code-consistency lens, per the lens overlap study. | [`fix-code-three-lenses`](design-fix-code-three-lenses.md) |  | 11m<br>11m | lenses, burler |
