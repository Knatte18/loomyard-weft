# Board

Rendered 2026-12-11 08:43 UTC; every age below is as of then.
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

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (8)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Reed rebuilds the tenter wrap at every strand revival instead of replaying reed.json** | [`reed-replay-rewrap`](design-reed-replay-rewrap.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 12h<br>42m | reed, shuttle |
| T7 | **A lym verb inside a tent never starts a hub daemon that dies with the tent** | [`daemon-in-tent`](design-daemon-in-tent.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>42m | shuttle, creel, farm |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Detect a _tenter/ change at the Bolt pull** | [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md) | darn · solid |  |  |  | 12h<br>3m | fabric, shuttle, config |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | E1 |  | 4d<br>30m | shed, creel, slack, farm |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Network policy for lym under tenter: starting _tenter section, account placeholder, alerts and outside channels**<br>• A starting _tenter network section, the account placeholder, tenter alerts to the orch, and the exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) |  | 2d<br>30m | shuttle, claude |
| E2 |  | **Decide whether the closed area reads its hub-wide grants from Bolt** | [`tenter-config-di-followup-9cd3e7`](design-tenter-config-di-followup-9cd3e7.md) |  | 12h<br>12h | config |
| E3 | L | **Build tenter into the lym binary, used only around agent launch** | [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md) |  | 15h<br>15h | shuttle, cli |
| E5 |  | **Probe write grants beneath guarded directories** | [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md) |  | 46m<br>46m | shuttle |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **A shuttle config that fails to load leaves gate runs and lym claude outside tenter**<br>• gateConfinement and operatorLaunchInTenter run unconfined when shuttle.yaml fails to load | [`tenting-read-fails-closed`](design-tenting-read-fails-closed.md) |  | 12h<br>45m | gate, shuttle |

## [P0 Root: entries under no project](project-root.md) (14)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The gate prebuilt store prunes a binary a live gate run still uses** | [`prebuilt-prune-live`](design-prebuilt-prune-live.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 2h<br>45m | gate, landing |
| T9 | **The sync field counts from the last empty ledger, not the oldest unpushed work**<br>• Board pushes succeed but the board ledger entry never clears while runs go, so sync shows a day | [`sync-field-never-clears`](design-sync-field-never-clears.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>42m | fabric, cli |
| T11 | **Sandbox doc says the board lives in a GitHub wiki**<br>• docs/sandbox-hub.md still describes Millhouse wiki records; lym uses the weft repository | [`sandbox-doc-wiki-stale`](design-sandbox-doc-wiki-stale.md) | darn · docs | landing · Finalize | neve | `B [2]` | 58m<br>42m | docs |
| T12 | **A fresh TypeScript task worktree has no node_modules, so npx fetches strangers** | [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md) | darn · solid | starting · Worktree-Create | neve |  | 46m<br>42m | gate, shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **A fresh clone warns that the build changed what the new hub config means** | [`fresh-hub-reconcile-notice`](design-fresh-hub-reconcile-notice.md) | darn · light |  | 1 |  | 46m<br>42m | config, fabric |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 16h<br>16h |  |

### Enhancements (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>23h | gate |
| E7 |  | **A TypeScript tier cannot reach a farm from neve: system node, no pairing** | [`ts-farm-node-toolchain`](design-ts-farm-node-toolchain.md) |  | 46m<br>46m | gate, farm |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 46m<br>46m | shuttle |
| E9 |  | **A new TypeScript hub needs its gate, lens and farm config typed by hand** | [`hub-language-setup-by-hand`](design-hub-language-setup-by-hand.md) |  | 46m<br>46m | config, gate |
| E10 | L | **A new hub board has no feature type, so a feature task is refused** | [`new-board-no-feature-type`](design-new-board-no-feature-type.md) |  | 46m<br>46m | board |
| E11 |  | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) |  | 46m<br>46m | fabric, loom |
| E13 |  | **Exit note on the fresh restart after a late resume refusal** | [`orch-exit-resume-followup-299ff4`](design-orch-exit-resume-followup-299ff4.md) |  | 27m<br>27m | orch |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T10 | **halt note: a repeated halt shows only the first halt's history entry** | [`halt-note-repeat-history`](design-halt-note-repeat-history.md) |  | 1h<br>42m | friction, loom |
