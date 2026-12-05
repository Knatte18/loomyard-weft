# Board

Rendered 2026-12-05 20:22 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **7** | **A** | **auto** | `7` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (6)

[`python`](design-python.md) · Age 9h · Owner `neve`

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **The literal scan exempts only code that runs on lym alone; the rest reads the language table**<br>• webster, weaver, gatecli, failuretrace and testcover still assume go.mod<br>• `beam: land_notice on` | [`language-literal-sweep`](design-language-literal-sweep.md) | darn · solid | T6 |  |  | 58m<br>14m | gate, webster, weaver |

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean | T14 |  |  | 7h<br>41m | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17<br>T15<br>T4 |  |  | 7h<br>1h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 7h<br>1h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 7h<br>1h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T20 |  |  | 7h<br>1h | quarry, parsers, loom, webster, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (0)

[`autonomy`](design-autonomy.md) · Age 7h · Owner `neve`

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (7)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **One per-hub switch, area.enabled, chooses area or no area**<br>• off by default now, on once the area is ready | [`area-enabled-switch`](design-area-enabled-switch.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 49m<br>49m | config, reed, cwd |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Each session reads and writes only the folders its role needs** | [`area-session-folders`](design-area-session-folders.md) | darn · solid | T12<br>T6 |  |  | 3h<br>31m | cwd, shuttle |

### Layer C (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | T7 |  |  | 9h<br>49m | slack, creel, orch, dobby |
| T10 | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) | darn · light | T5 |  |  | 3h<br>49m | shuttle, claude |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light | T5<br>T12 |  |  | 3h<br>49m | cwd, docs |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E7 |  | **lym config area works from a host shell on a stopped area hub** | [`area-config-from-host`](design-area-config-from-host.md) | T12 |  | 6m<br>5m | config |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **lym beam start from a host shell boots an area hub through the supervisor** | [`beam-start-boots-area`](design-beam-start-boots-area.md) | T12 |  | 6m<br>5m | reed, config |

## [P0 Root: entries under no project](project-root.md) (19)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch role per worktree with only the sections its config has active**<br>• role.md and role-autonomy.md render from the resolved config: request-mail sections on demand, one autonomy column, duplicates out | [`orch-role-render-active`](design-orch-role-render-active.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>1h | orch, config |
| T3 | **The board README shows a parked entry and its reason**<br>• list --text shows parked; the Bolt README does not | [`readme-shows-parked`](design-readme-shows-parked.md) | darn · light | landing · Finalize | neve | `B [2]` | 52m<br>11m | board |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | landing · Finalize | neve | `B [2]` | 4h<br>3h | farm, gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Rename the jacquard recipe to arras**<br>• jacquard is heavy to type; arras is retired and free | [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md) | darn · speed | T1<br>T12<br>T15<br>T3 |  |  | 2h<br>10m | shed, loom, config, heddle, docs |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) | darn · light | T15<br>T6 |  |  | 1h<br>31m | farm, dotnet |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | T1<br>T6 |  |  | 1h<br>31m | orch |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>3h | farm |

### Enhancements (12)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for area-enabled-switch: In scope, option (a): rewrite the `Local files` bullet at pattern/PATTERN-config-layers.md:66-67 so that it keeps the area file outside every layer, read only by internal/areaengine from outside the area, and says the hub-wide `area.enabled` switch is the one hub-layer area setting, which internal/areaengine reads with no symbolic link followed. Land that text in this diff, since the board entry asks for the switch in the hub's config.** | [`area-enabled-swi-ruling-4737cf`](design-area-enabled-swi-ruling-4737cf.md) |  |  | 6m<br>6m |  |
| E2 |  | **Raddle-Write gets one review seat, as Describe has**<br>• raddle alone is not good enough; tune it with one review seat, not a perch | [`raddle-review-seat`](design-raddle-review-seat.md) |  |  | 1h<br>1h | loom, shed, burler |
| E3 |  | **Decision for area-enabled-switch: Accepted, option (a): with the switch on, the hub's tmux server boots only through the supervisor inside its area. From a host shell, lym beam start keeps refusing and names lym area start and lym reed attach. That meets the entry's "boots inside its area through the supervisor".** | [`area-enabled-swi-ruling-98bf44`](design-area-enabled-swi-ruling-98bf44.md) |  |  | 6m<br>6m |  |
| E4 |  | **Decision for area-enabled-switch: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area after its next start until its switch is on, and lym area start refuses until then and names the switch.** | [`area-enabled-swi-ruling-1237b4`](design-area-enabled-swi-ruling-1237b4.md) |  |  | 6m<br>6m |  |
| E5 |  | **Decision for area-enabled-switch: Accepted, option (a): the guard keeps host-shell lym writes out of an area hub's tree, which agents write. The area stays off-switchable by removing the area file from a host shell, or by a write from a pane of the hub's server, as the change description records.** | [`area-enabled-swi-ruling-ced822`](design-area-enabled-swi-ruling-ced822.md) |  |  | 6m<br>6m |  |
| E6 |  | **A gate pass recorded by tree hash spares a repeat run of the same gate** | [`gate-pass-reuse`](design-gate-pass-reuse.md) |  |  | 36m<br>36m | gate, landing |
| E8 |  | **Decision for orch-role-render-active: Accept the reached size (orch-role.md 44,672 to 36,553 bytes, plus the autonomy column cut) as the board entry's own per-task pointer rule makes it; the half-the-bytes figure is an aim, not a requirement.** | [`orch-role-render-ruling-066a9e`](design-orch-role-render-ruling-066a9e.md) |  |  | 5m<br>5m |  |
| E9 |  | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | T1 |  | 3m<br>3m | orch, heddle |
| E10 |  | **Decision for orch-role-render-active: Accept the reached size (orch-role.md 44,672 to 36,553 bytes, role-autonomy.md 22,472 to 20,545 bytes before rows are left out), which the board entry's own per-task pointer rule caps; the half-the-bytes figure is an aim, not a requirement.** | [`orch-role-render-ruling-0594ea`](design-orch-role-render-ruling-0594ea.md) |  |  | 3m<br>3m |  |
| E11 |  | **Decision for area-enabled-switch: Accepted, option (a): with the switch on, the hub's tmux server boots only through the supervisor inside its area; from a host shell lym beam start keeps refusing and names lym area start and lym reed attach, which meets the entry's "boots inside its area through the supervisor".** | [`area-enabled-swi-ruling-da9cef`](design-area-enabled-swi-ruling-da9cef.md) |  |  | 0m<br>0m |  |
| E12 |  | **Decision for area-enabled-switch: Accepted, option (a), under the operator decision "off by default now": a hub with an area file runs with no area from its next start until its switch is on.** | [`area-enabled-swi-ruling-e75a71`](design-area-enabled-swi-ruling-e75a71.md) |  |  | 0m<br>0m |  |
| E13 |  | **Decision for area-enabled-switch: Accepted, option (a): the guard keeps host-shell lym writes out of an area hub's tree, and the area can still be turned off by removing the area file from a host shell or by a write from a pane of the hub's server, as the change description records.** | [`area-enabled-swi-ruling-e9c548`](design-area-enabled-swi-ruling-e9c548.md) |  |  | 0m<br>0m |  |
