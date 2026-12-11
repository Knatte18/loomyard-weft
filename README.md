# Board

Rendered 2026-12-11 07:45 UTC; every age below is as of then.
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

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (9)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Refuse a session launch whose tent can write lym-run files** | [`tent-policy-probe`](design-tent-policy-probe.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 12h<br>11h | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>13h | shed, creel, slack, farm |

### Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Reed rebuilds the tenter wrap at every strand revival instead of replaying reed.json** | [`reed-replay-rewrap`](design-reed-replay-rewrap.md) |  | 11h<br>11h | reed, shuttle |
| B2 |  | **A lym verb inside a tent never starts a hub daemon that dies with the tent** | [`daemon-in-tent`](design-daemon-in-tent.md) |  | 11h<br>11h | shuttle, creel, farm |
| B3 |  | **A shuttle config that fails to load leaves gate runs and lym claude outside tenter**<br>• gateConfinement and operatorLaunchInTenter run unconfined when shuttle.yaml fails to load | [`tenting-read-fails-closed`](design-tenting-read-fails-closed.md) |  | 11h<br>55m |  |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 2d<br>1h | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 11h<br>11h | config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) |  | 14h<br>14h | shuttle, cli |
| E4 |  | **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) |  | 11h<br>11h | shuttle, config |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Record a window moved by hand as its new home**<br>• Read where the hub windows stand now and then, so a window the operator moved opens there at the next start | [`window-home-follows-move`](design-window-home-follows-move.md) | darn · solid | Darn-Write | neve | `B [2]` | 25m<br>4m | termwindow, dobby |
| T2 | **Trial a darn run on a TypeScript sandbox hub**<br>• Find what lym lacks for Node and TypeScript hubs by running one task on a small TS repository | [`typescript-hub-trial`](design-typescript-hub-trial.md) | darn · driver | starting · Worktree-Create | neve |  | 14m<br>0m | gate |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 15h<br>15h |  |

### Bugs (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B4 |  | **The gate prebuilt store prunes a binary a live gate run still uses** | [`prebuilt-prune-live`](design-prebuilt-prune-live.md) |  | 1h<br>5m | gate, landing |
| B5 |  | **The sync field counts from the last empty ledger, not the oldest unpushed work**<br>• Board pushes succeed but the board ledger entry never clears while runs go, so sync shows a day | [`sync-field-never-clears`](design-sync-field-never-clears.md) |  | 22m<br>22m | fabric, cli |
| B6 |  | **Finalize: the spent halt names parent merges and later commits as fixer commits** | [`finalize-spent-fixer-range`](design-finalize-spent-fixer-range.md) |  | 5m<br>5m | landing |
| B7 |  | **halt note: a repeated halt shows only the first halt's history entry** | [`halt-note-repeat-history`](design-halt-note-repeat-history.md) |  | 5m<br>5m | friction, loom |
| B8 |  | **Sandbox doc says the board lives in a GitHub wiki**<br>• docs/sandbox-hub.md still describes Millhouse wiki records; lym uses the weft repository | [`sandbox-doc-wiki-stale`](design-sandbox-doc-wiki-stale.md) |  | 0m<br>0m | docs |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Ship the gitignore-or-exclude rule to every hub**<br>• Build-tool ignores go in .gitignore, anything showing lym was used goes in info/exclude | [`heddle-ignore-vs-exclude`](design-heddle-ignore-vs-exclude.md) |  | 10m<br>10m | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>22h | gate |
