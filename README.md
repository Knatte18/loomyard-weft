# Board

Rendered 2026-12-06 10:25 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **4** | **A** | **auto** | `7` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (7)

[`python`](design-python.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **The literal scan exempts only code that runs on lym alone; the rest reads the language table**<br>• webster, weaver, gatecli, failuretrace and testcover still assume go.mod<br>• `beam: land_notice on` | [`language-literal-sweep`](design-language-literal-sweep.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 15h<br>14h | gate, webster, weaver |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Go-kind literal exemptions still reached on a non-Go hub**<br>• four exempt go-kind sites run without their kind chosen | [`go-kind-literal-reach`](design-go-kind-literal-reach.md) | darn · solid | T14 |  |  | 13h<br>20m | parsers, gate, dotnet |

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | arras · lean | T14<br>T1 |  |  | 22h<br>20m | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | arras · lean | T17 |  |  | 22h<br>15h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | arras · lean | T18 |  |  | 22h<br>15h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 22h<br>15h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | arras · lean | T20 |  |  | 22h<br>15h | quarry, parsers, loom, webster, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (0)

[`autonomy`](design-autonomy.md) · Age 21h · Owner `neve`

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (6)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Each session reads and writes only the folders its role needs** | [`area-session-folders`](design-area-session-folders.md) | darn · solid | landing · Finalize | neve | `B [2]` | 17h<br>14h | cwd, shuttle |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | landing · Finalize | neve | `B [2]` | 23h<br>14h | slack, creel, orch, dobby |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Choosing area or no area is easy: one start verb, a host-shell switch and a warning** | [`area-switch-ease`](design-area-switch-ease.md) | darn · solid | T5 |  |  | 14h<br>14h | reed, config |
| T10 | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) | darn · light | T5 |  |  | 17h<br>14h | shuttle, claude |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light | T5<br>T6 |  |  | 17h<br>20m | cwd, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A hub daemon a narrowed area session starts runs in that session's narrow domain** | [`area-session-daemon-domain`](design-area-session-daemon-domain.md) |  | 13h<br>13h |  |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **HEDDLE.md shows an entry that reaches several files once, naming each file**<br>• an agents-file entry looks duplicated in the overview | [`heddle-md-entry-once`](design-heddle-md-entry-once.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 43m<br>43m | heddle |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light | Code-Bouncer | neve | `B [2]` | 14h<br>14h | orch, heddle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A non-root farm server fails its start probe with EPERM** | [`farm-nonroot-start-probe`](design-farm-nonroot-start-probe.md) | darn · light |  | 1 |  | 0m<br>0m | farm |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Decision for area-session-folders: Accept the gap, with no revival-time wrapping. State in docs/overview.md's area paragraph that a strand stored before its hub's area was turned on, or before this change landed, resumes unnarrowed until it is launched afresh.** | [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md) | darn · solid | T5 |  |  | 1h<br>20m | docs |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 15h<br>13h | loom, stencil |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>17h | farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 1h<br>1h | claude |
| E4 |  | **Decision for area-relay-daemon-start: Accept the gap. No seam lets a caller's test run as inside an area, every caller passes the required startCreel argument, and TestEnsureRelay's inside-an-area starter rows stand in for the caller-level test.** | [`area-relay-daemo-ruling-737bd2`](design-area-relay-daemo-ruling-737bd2.md) |  | 20m<br>20m |  |
