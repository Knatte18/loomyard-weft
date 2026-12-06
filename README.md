# Board

Rendered 2026-12-06 10:07 UTC; every age below is as of then.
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
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (7)

[`python`](design-python.md) · Age 23h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **The literal scan exempts only code that runs on lym alone; the rest reads the language table**<br>• webster, weaver, gatecli, failuretrace and testcover still assume go.mod<br>• `beam: land_notice on` | [`language-literal-sweep`](design-language-literal-sweep.md) | darn · solid | Darn-Write | neve | `B [2]` | 14h<br>13h | gate, webster, weaver |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Go-kind literal exemptions still reached on a non-Go hub**<br>• four exempt go-kind sites run without their kind chosen | [`go-kind-literal-reach`](design-go-kind-literal-reach.md) | darn · solid | T14 |  |  | 12h<br>3m | parsers, gate, dotnet |

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | arras · lean | T14<br>T1 |  |  | 21h<br>3m | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | arras · lean | T17 |  |  | 21h<br>15h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | arras · lean | T18 |  |  | 21h<br>15h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 21h<br>15h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | arras · lean | T20 |  |  | 21h<br>14h | quarry, parsers, loom, webster, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (0)

[`autonomy`](design-autonomy.md) · Age 20h · Owner `neve`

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
| T2 | **Choosing area or no area is easy: one start verb, a host-shell switch and a warning** | [`area-switch-ease`](design-area-switch-ease.md) | darn · solid | T5 |  |  | 13h<br>13h | reed, config |
| T10 | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) | darn · light | T5 |  |  | 17h<br>14h | shuttle, claude |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light | T5<br>T6 |  |  | 17h<br>3m | cwd, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A hub daemon a narrowed area session starts runs in that session's narrow domain** | [`area-session-daemon-domain`](design-area-session-daemon-domain.md) |  | 12h<br>12h |  |

## [P0 Root: entries under no project](project-root.md) (8)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The orch role reaches half its start bytes: request pointers only where a run sets the key** | [`orch-role-cut-further`](design-orch-role-cut-further.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 13h<br>13h | orch, heddle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **HEDDLE.md shows an entry that reaches several files once, naming each file**<br>• an agents-file entry looks duplicated in the overview | [`heddle-md-entry-once`](design-heddle-md-entry-once.md) | darn · light |  | 1 |  | 25m<br>25m | heddle |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Decision for area-session-folders: Accept the gap, with no revival-time wrapping. State in docs/overview.md's area paragraph that a strand stored before its hub's area was turned on, or before this change landed, resumes unnarrowed until it is launched afresh.** | [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md) | darn · solid | T5 |  |  | 55m<br>3m | docs |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 14h<br>12h | loom, stencil |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>17h | farm |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 48m<br>48m | claude |
| E3 |  | **Decision for stale-5h-reading-caps-account: Keep the code: an unrated account with a seven-day reading but no five-hour reading keeps the fallback cap, since the decision's lift rests on a reset five-hour window and such a plan has no five-hour forecast to bound it.** | [`stale-5h-reading-ruling-8d2b15`](design-stale-5h-reading-ruling-8d2b15.md) |  | 35m<br>35m |  |
| E4 |  | **Decision for area-relay-daemon-start: Accept the gap. No seam lets a caller's test run as inside an area, every caller passes the required startCreel argument, and TestEnsureRelay's inside-an-area starter rows stand in for the caller-level test.** | [`area-relay-daemo-ruling-737bd2`](design-area-relay-daemo-ruling-737bd2.md) |  | 3m<br>3m |  |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T7 | **The heddle text lym ships says each rule in as few words as it needs**<br>• board-policy first: same rules, far fewer words<br>• `darn: writer opus[medium]` | [`heddle-shipped-tighten`](design-heddle-shipped-tighten.md) |  | 30m<br>30m | heddle, docs |
