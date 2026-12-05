# Board

Rendered 2026-12-05 19:45 UTC; every age below is as of then.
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

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (8)

[`python`](design-python.md) · Age 9h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Language table, part 3: plan checks, citations and loom fmt read the rows, and a literal scan** | [`language-table-plan`](design-language-table-plan.md) | darn · solid | Friction-Reflect | neve | `B [2]` | 5h<br>5h | parsers, loom, webster, stencil, docs, quarry |

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean | T27<br>E3<br>E4 |  |  | 7h<br>4m | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17<br>T15<br>T4 |  |  | 7h<br>1h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 7h<br>1h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 7h<br>1h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T20<br>T27<br>T9 |  |  | 7h<br>29m | quarry, parsers, loom, webster, gate |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Sweep the Go literals left outside the language table**<br>• webster, weaver, gatecli, failuretrace and testcover still assume go.mod | [`language-literal-sweep`](design-language-literal-sweep.md) | T27 |  | 21m<br>20m | gate, webster, weaver, friction |
| E4 |  | **C# card seeds follow the csharp plan kind**<br>• CardCSharpSeeds stays ungated after language-table-plan; D3 asked for it behind the plan kind | [`csharp-seeds-by-plan-kind`](design-csharp-seeds-by-plan-kind.md) | T27 |  | 10m<br>10m | parsers, dotnet, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (1)

[`autonomy`](design-autonomy.md) · Age 6h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The dobby starts, concludes and hands on a cold triage agent at full autonomy** | [`triage-agent-dobby`](design-triage-agent-dobby.md)<br>[Sketch](decision-triage-agent-dobby.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | dobby, orch, config, shuttle, stencil, heddle, docs, landing |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **One per-hub switch, area.enabled, chooses area or no area**<br>• off by default now, on once the area is ready | [`area-enabled-switch`](design-area-enabled-switch.md) | darn · light | Darn-Write | neve | `B [2]` | 12m<br>12m | config, reed, cwd |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Each session reads and writes only the folders its role needs** | [`area-session-folders`](design-area-session-folders.md) | darn · solid | T12 |  |  | 2h<br>12m | cwd, shuttle |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) | darn · light | T5 |  |  | 2h<br>12m | shuttle, claude |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light | T5<br>T12 |  |  | 2h<br>11m | cwd, docs |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | T7 |  |  | 9h<br>11m | slack, creel, orch, dobby |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **The orch sets and lifts parked on the operator's word**<br>• the board refuses the orch a park the operator asked for, which defeats parked | [`orch-can-park`](design-orch-can-park.md) | darn · light | landing · Finalize | neve | `B [2]` | 17m<br>17m | board, orch |
| T9 | **Remove the retired arras recipe from the whole repository**<br>• arras is retired yet still in use, hidden; remove it before jacquard takes its name | [`arras-remove`](design-arras-remove.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 30m<br>30m | shed, loom, board, profiles, config, docs |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | Darn-Write | neve | `B [2]` | 4h<br>2h | farm, gate |

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch role per worktree with only the sections its config has active**<br>• role.md and role-autonomy.md render from the resolved config: request-mail sections on demand, one autonomy column, duplicates out | [`orch-role-render-active`](design-orch-role-render-active.md) | darn · solid | T6 |  |  | 1h<br>1h | orch, config |
| T3 | **The board README shows a parked entry and its reason**<br>• list --text shows parked; the Bolt README does not | [`readme-shows-parked`](design-readme-shows-parked.md) | darn · light | T2 |  |  | 15m<br>15m | board |
| T4 | **The farm skips the dotnet packages test when dotnet errors on its shared-memory folder**<br>• dotnet nuget locals fails with ENOENT on the farm, and the test skips instead of failing | [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md) | darn · light | T15 |  |  | 1h<br>1h | farm, dotnet |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **A lost restart line can drop an orch role change**<br>• the reread notice lives only in file times against LaunchedAt; keep it owed until handed | [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md) | darn · light | T1 |  |  | 1h<br>1h | orch |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2h | farm |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Rename the jacquard recipe to arras**<br>• jacquard is heavy to type; arras is retired and free | [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md) | T9 |  | 1h<br>30m | shed, loom, config, heddle, docs |
| E2 |  | **Raddle-Write gets one review seat, as Describe has**<br>• raddle alone is not good enough; tune it with one review seat, not a perch | [`raddle-review-seat`](design-raddle-review-seat.md) | T9 |  | 24m<br>24m | loom, shed, burler |
| E5 |  | **Decision for language-table-plan: CardCSharpSeeds stays ungated by plan kind: only the dotnet-projects scope kind calls it, and gating it would change a go or none plan's seeds on a dotnet hub against the goal's unchanged behaviour.** | [`language-table-p-ruling-ec18bf`](design-language-table-p-ruling-ec18bf.md) |  |  | 9m<br>9m |  |
