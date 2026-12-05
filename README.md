# Board

Rendered 2026-12-05 14:29 UTC; every age below is as of then.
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

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (10)

[`python`](design-python.md) · Age 4h · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The pytest counter reads JUnit XML results, on this machine and returned from the farm** | [`pytest-counter`](design-pytest-counter.md)<br>[Sketch](decision-pytest-counter.md) | jacquard · lean |  | 1 | `B [2]` | 2h<br>1h | gate, farm |

### Draft (9)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Language table, part 1: the table, and the gate, build cache, shell guard and landing reading it** | [`language-table-gate`](design-language-table-gate.md) | darn · solid | T2<br>T15 |  |  | 0m<br>0m | gate, config, landing, process, pattern, heddle, docs |
| T9 | `draft` **Adding a language is one row of lym's shipped language table** | [`language-table`](design-language-table.md)<br>[Sketch](decision-language-table.md) | jacquard · solid | T2<br>T15 |  |  | 25m<br>2m | gate, farm, parsers, loom, config, process, landing, webster, dotnet, docs, pattern, heddle, stencil |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean | T15 |  |  | 2h<br>1h | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17 |  |  | 2h<br>1h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 2h<br>1h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 2h<br>2h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T19<br>E2 |  |  | 2h<br>1h | quarry, parsers, loom, webster, gate |
| T26 | `draft` **Language table, part 2: the farm's toolchain and dependency seams read the rows** | [`language-table-farm`](design-language-table-farm.md) | darn · solid | T5 |  |  | 0m<br>0m | farm, docs |
| T27 | `draft` **Language table, part 3: plan checks, citations and loom fmt read the rows, and a literal scan** | [`language-table-plan`](design-language-table-plan.md) | darn · solid | T26 |  |  | 0m<br>0m | parsers, loom, webster, stencil, docs, quarry |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (5)

[`autonomy`](design-autonomy.md) · Age 1h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **At full lym re-runs once a landing halted on a transient kind** | [`full-landing-rerun`](design-full-landing-rerun.md)<br>[Sketch](decision-full-landing-rerun.md) | darn · light | landing · Finalize | neve | `B [2]` | 2h<br>1h | landing, shed |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A stop that waits for a human is a knock-off, and the orch takes the calls full gives it** | [`full-knock-off`](design-full-knock-off.md)<br>[Sketch](decision-full-knock-off.md) | darn · solid | T10<br>T11<br>T16 |  |  | 2h<br>1h | dobby, slack, creel, report, orch, heddle, shed, burler, config, stencil, docs |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Slack carries only lines that ask the operator to act, never release or other status lines** | [`slack-action-lines-only`](design-slack-action-lines-only.md) | darn · light | T12 |  |  | 2h<br>1h | orch, slack, stencil |
| T7 | **A cold triage agent turns a batch of covered notes into darn tasks under full autonomy**<br>• Under full autonomy, the dobby starts a cold one-shot agent with a fitted model, such as Sonnet for bug notes, to bundle a triage batch into darn tasks, instead of waking the orch. | [`full-triage-agent`](design-full-triage-agent.md) | motif | T12 |  |  | 3h<br>1h | dobby, board, orch |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **The piecer: a cold agent per run notice or chase at full, and the orch's seating of calls** | [`full-piecer`](design-full-piecer.md)<br>[Sketch](decision-full-piecer.md) | darn · light |  |  |  | 2h<br>1h | dobby, orch, stencil, shuttle, docs |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | Darn-Write | neve | `B [2]` | 9d<br>4h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | T12 |  |  | 3h<br>2h | slack, creel, orch, dobby |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A writable descriptor open when the area restricts itself keeps its rights inside the area**<br>• The Landlock trial showed that a descriptor opened before the restriction keeps write and truncate rights after it; the area start must hold no writable descriptor it does not mean to pass in. | [`area-open-fds-at-restrict`](design-area-open-fds-at-restrict.md) |  | 3h<br>3h | process |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Inside the area Go is denied its telemetry file under ~/.config/go**<br>• Set GOTELEMETRY=off in the area environment, or grant nothing and let the denial stand. | [`area-go-telemetry`](design-area-go-telemetry.md) |  | 3h<br>3h | shuttle |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 3d<br>4h | tools |

## [P0 Root: entries under no project](project-root.md) (18)

Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shell guard denies rm -rf of a tmp path whole but allows rm -r** | [`shellguard-rm-rf-vs-rm-r`](design-shellguard-rm-rf-vs-rm-r.md) | darn · light | landing · Finalize | neve | `B [2]` | 22m<br>22m | process |
| T2 | **Reading a long gate target list still costs the second symptom of issue #394** | [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md) | darn · light | halted · Finalize | neve | `B [2]` | 2h<br>1h | gate |
| T6 | **Research entry leaves unclear who runs trial programs and from where** | [`research-entry-who-runs-trials`](design-research-entry-who-runs-trials.md) | darn · light | landing · Finalize | neve | `B [2]` | 22m<br>22m | stencil, shuttle, process |
| T14 | **lym beam start relaunching the orch from the orch's own pane leaves the hub with no orch** | [`beam-start-kills-own-orch`](design-beam-start-kills-own-orch.md) | darn · solid | Darn-Write | neve | `B [2]` | 7m<br>5m | orch, reed |

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Measure farm run time before and after the shared build store** | [`farm-build-store-timing`](design-farm-build-store-timing.md) | darn · research | T2 |  |  | 2h<br>1h | farm, gate |
| T24 | **lym gate test refuses every call when the hub declares no gate.tiers.tier0** | [`gate-test-refuses-without-tier0`](design-gate-test-refuses-without-tier0.md) | darn · light | T2 |  |  | 1h<br>9m | gate, burler |
| T25 | **Finalize blocks on an uncommitted edit a review agent left, and no role of the run may commit or drop it** | [`finalize-uncommitted-leftover`](design-finalize-uncommitted-leftover.md) | darn · solid | T10 |  |  | 59m<br>37m | landing, shed, burler |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Farm: a refused build rerun turns void after the build, and two hubs replace each other's farm server** | [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md) | darn · solid | T2<br>T13 |  |  | 2h<br>1h | farm, gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) | darn · light | T2<br>T13<br>T3 |  |  | 2h<br>1h | gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light | T2<br>T13<br>T3<br>T22 |  |  | 2h<br>1h | gate |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2d | shuttle |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 4h<br>31m | farm, gate, testkit, dotnet |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Wait: quarry tags v0.5.0 with its Python glyph alphabet** | [`quarry-v050-tagged`](design-quarry-v050-tagged.md) |  | 2h<br>2h | quarry |
| E3 |  | **Decision for report-landed-extract-hangs: Accept the gap; the indexed slugs the board entry names now list and extract in under a second, and the tens of seconds left on older derived slugs is out of this task's fix.** | [`report-landed-ex-ruling-d9ca91`](design-report-landed-ex-ruling-d9ca91.md) |  | 4m<br>4m |  |

### Features (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |
| F2 |  | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) |  | 1h<br>1h | claude, shuttle |
| F3 |  | **Leaving the orch with Ctrl+C twice ends only the orch, and bringing it back is awkward** | [`orch-exit-stops-or-relaunches`](design-orch-exit-stops-or-relaunches.md) |  | 53m<br>53m | orch, reed |
