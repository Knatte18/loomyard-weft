# Board

Rendered 2026-12-10 20:16 UTC; every age below is as of then.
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

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (11)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Run gate tiers, raw Verify lines, Drift, the hardener deploy and rename checks under the hub _tenter** | [`tent-gate-family`](design-tent-gate-family.md) | darn · solid | starting · Worktree-Create | neve |  | 49m<br>49m | gate, drift, webster, profiles |
| T4 | **lym git calls ignore repository hooks and program-running git config** | [`gitexec-hardening`](design-gitexec-hardening.md) | darn · solid | landing · Finalize | neve | `A [1]` | 49m<br>49m | git, fabric |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Worktree config layer refuses executable keys and shuttle.tenting** | [`worktree-config-no-exec`](design-worktree-config-no-exec.md) | darn · solid |  | 1 |  | 49m<br>49m | config, reed, shuttle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Refuse a session launch whose tent can write lym-run files** | [`tent-policy-probe`](design-tent-policy-probe.md) | darn · solid | T5 |  |  | 49m<br>0m | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>1h | shed, creel, slack, farm |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Reed rebuilds the tenter wrap at every strand revival instead of replaying reed.json** | [`reed-replay-rewrap`](design-reed-replay-rewrap.md) |  | 0m<br>0m | reed, shuttle |
| B2 |  | **A lym verb inside a tent never starts a hub daemon that dies with the tent** | [`daemon-in-tent`](design-daemon-in-tent.md) |  | 0m<br>0m | shuttle, creel, farm |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 2d<br>1h | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 22m<br>22m | config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) |  | 3h<br>2h | shuttle, cli |
| E4 |  | **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) |  | 16m<br>16m | shuttle, config |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **One shared _tenter in Bolt for every LLM session, and restart sessions when tenting changes**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) |  | 1d<br>1h | shuttle, config, reed |

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Merge the hub config layer and P0's config into one** | [`drop-hub-max-runs`](design-drop-hub-max-runs.md) | darn · solid | landing · Finalize | neve | `A [1]` | 5h<br>1h | dobby, config, reconcile |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 4h<br>4h |  |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>10h | gate |
