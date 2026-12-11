# Board

Rendered 2026-12-11 08:10 UTC; every age below is as of then.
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

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (10)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Refuse a session launch whose tent can write lym-run files** | [`tent-policy-probe`](design-tent-policy-probe.md) | darn · solid | Code-Bouncer | neve | `B [2]` | 12h<br>11h | shuttle, claude |
| T7 | **A lym verb inside a tent never starts a hub daemon that dies with the tent** | [`daemon-in-tent`](design-daemon-in-tent.md) | darn · solid | Darn-Write | neve | `B [2]` | 11h<br>10m | shuttle, creel, farm |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A shuttle config that fails to load leaves gate runs and lym claude outside tenter**<br>• gateConfinement and operatorLaunchInTenter run unconfined when shuttle.yaml fails to load | [`tenting-read-fails-closed`](design-tenting-read-fails-closed.md) | darn · solid |  | 1 |  | 11h<br>12m | gate, shuttle |
| T5 | **Reed rebuilds the tenter wrap at every strand revival instead of replaying reed.json** | [`reed-replay-rewrap`](design-reed-replay-rewrap.md) | darn · solid |  | 2 |  | 11h<br>10m | reed, shuttle |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>13h | shed, creel, slack, farm |

### Enhancements (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 2d<br>1h | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 12h<br>12h | config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) |  | 15h<br>14h | shuttle, cli |
| E4 |  | **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) |  | 12h<br>12h | shuttle, config |
| E5 |  | **Probe write grants beneath guarded directories** | [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md) |  | 14m<br>14m | shuttle |

## [P0 Root: entries under no project](project-root.md) (16)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Record a window moved by hand as its new home**<br>• Read where the hub windows stand now and then, so a window the operator moved opens there at the next start | [`window-home-follows-move`](design-window-home-follows-move.md) | darn · solid | Friction-Reflect | neve | `B [2]` | 51m<br>30m | termwindow, dobby |
| T4 | **The gate prebuilt store prunes a binary a live gate run still uses** | [`prebuilt-prune-live`](design-prebuilt-prune-live.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>12m | gate, landing |
| T8 | **An orch left with Ctrl+C comes back as the same session**<br>• The watcher relaunch after an exit in the pane resumes the recorded session instead of starting fresh | [`orch-exit-resumes`](design-orch-exit-resumes.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 11m<br>10m | orch |
| T9 | **The sync field counts from the last empty ledger, not the oldest unpushed work**<br>• Board pushes succeed but the board ledger entry never clears while runs go, so sync shows a day | [`sync-field-never-clears`](design-sync-field-never-clears.md) | darn · solid | Darn-Write | neve | `B [2]` | 48m<br>10m | fabric, cli |

### Ready (4)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **halt note: a repeated halt shows only the first halt's history entry** | [`halt-note-repeat-history`](design-halt-note-repeat-history.md) | darn · light |  | 3 |  | 31m<br>10m | friction, loom |
| T11 | **Sandbox doc says the board lives in a GitHub wiki**<br>• docs/sandbox-hub.md still describes Millhouse wiki records; lym uses the weft repository | [`sandbox-doc-wiki-stale`](design-sandbox-doc-wiki-stale.md) | darn · docs |  | 4 |  | 26m<br>10m | docs |
| T12 | **A fresh TypeScript task worktree has no node_modules, so npx fetches strangers** | [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md) | darn · solid |  | 5 |  | 13m<br>10m | gate, shuttle |
| T13 | **A fresh clone warns that the build changed what the new hub config means** | [`fresh-hub-reconcile-notice`](design-fresh-hub-reconcile-notice.md) | darn · light |  | 6 |  | 13m<br>10m | config, fabric |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 16h<br>15h |  |

### Enhancements (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>22h | gate |
| E7 |  | **A TypeScript tier cannot reach a farm from neve: system node, no pairing** | [`ts-farm-node-toolchain`](design-ts-farm-node-toolchain.md) |  | 13m<br>13m | gate, farm |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 13m<br>13m | shuttle |
| E9 |  | **A new TypeScript hub needs its gate, lens and farm config typed by hand** | [`hub-language-setup-by-hand`](design-hub-language-setup-by-hand.md) |  | 13m<br>13m | config, gate |
| E10 | L | **A new hub board has no feature type, so a feature task is refused** | [`new-board-no-feature-type`](design-new-board-no-feature-type.md) |  | 13m<br>13m | board |
| E11 |  | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) |  | 13m<br>13m | fabric, loom |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Trial a darn run on a TypeScript sandbox hub**<br>• Find what lym lacks for Node and TypeScript hubs by running one task on a small TS repository | [`typescript-hub-trial`](design-typescript-hub-trial.md) |  | 40m<br>26m | gate |
