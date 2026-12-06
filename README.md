# Board

Rendered 2026-12-06 11:28 UTC; every age below is as of then.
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

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (6)

[`python`](design-python.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Go-kind literal exemptions still reached on a non-Go hub**<br>• four exempt go-kind sites run without their kind chosen | [`go-kind-literal-reach`](design-go-kind-literal-reach.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 14h<br>1h | parsers, gate, dotnet |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | arras · lean | T1 |  |  | 23h<br>20m | gate, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | arras · lean | T17 |  |  | 23h<br>20m | farm, gate, docs |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | arras · lean | T18 |  |  | 23h<br>20m | farm, gate, docs |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 23h<br>20m | docs |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | arras · lean | T20 |  |  | 23h<br>20m | quarry, parsers, gate, docs |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (0)

[`autonomy`](design-autonomy.md) · Age 22h · Owner `neve`

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Choosing area or no area is easy: one start verb, a host-shell switch and a warning** | [`area-switch-ease`](design-area-switch-ease.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 15h<br>15h | reed, config |
| T10 | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) | darn · light | landing · Finalize | neve | `B [2]` | 18h<br>15h | shuttle, claude |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light |  | 1 |  | 18h<br>1h | cwd, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A hub daemon a narrowed area session starts runs in that session's narrow domain** | [`area-session-daemon-domain`](design-area-session-daemon-domain.md) |  | 14h<br>14h |  |

## [P0 Root: entries under no project](project-root.md) (6)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Measure every package's test time again, tier2 included, and rank the packages to rewrite** | [`test-time-remeasure`](design-test-time-remeasure.md) | darn · research | Darn-Write | neve | `B [2]` | 1h<br>59m | gate, testkit |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | `draft` **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · light |  |  |  | 16h<br>14h | loom, stencil |

### Research (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | T10 |  | 9m<br>9m | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  |  | 3d<br>18h | farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 2h<br>2h | claude |
| E3 |  | **Decision for area-switch-ease: Option (a): from a host shell over an area hub, allow only a plain `lym config area --set enabled=true\|false` (no --layer, --unset, --print, --resolved, editor or reconcile). Write the area module's board file through areaengine.OpenBeneath, following no link under the hub, and run no git commit or push from outside the area, leaving the commit to the next board sync. Refuse every other form with a way forward. Add a test that pins the refusal and the no-git write.** | [`area-switch-ease-ruling-4ae4b2`](design-area-switch-ease-ruling-4ae4b2.md) |  | 5m<br>5m |  |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **Decision for area-session-folders: Accept the gap, with no revival-time wrapping. State in docs/overview.md's area paragraph that a strand stored before its hub's area was turned on, or before this change landed, resumes unnarrowed until it is launched afresh.** | [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md) |  | 2h<br>1h | docs |
