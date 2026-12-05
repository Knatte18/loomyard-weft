# Board

Rendered 2026-12-05 13:08 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **6** | **B** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (7)

[`python`](design-python.md) · Age 2h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **One scoper table with a python row, the python impact derivation and .py in the shell guard** | [`python-scoper`](design-python-scoper.md)<br>[Sketch](decision-python-scoper.md) | darn · light | landing · Finalize | neve | `B [2]` | 45m<br>45m | gate, dobby, process |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The pytest counter reads JUnit XML results, on this machine and returned from the farm** | [`pytest-counter`](design-pytest-counter.md)<br>[Sketch](decision-pytest-counter.md) | jacquard · lean | T14 |  |  | 45m<br>34m | gate, farm |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean | T15 |  |  | 45m<br>34m | gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17 |  |  | 45m<br>34m | farm, gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T19 | **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 45m<br>34m | farm, gate, docs |

### Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 45m<br>45m | docs |
| T21 | **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T19<br>E2 |  |  | 45m<br>34m | quarry, parsers, loom, webster, gate |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | Darn-Write | neve | `B [2]` | 9d<br>2h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | T12 |  |  | 2h<br>1h | slack, creel, orch, dobby |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A writable descriptor open when the area restricts itself keeps its rights inside the area**<br>• The Landlock trial showed that a descriptor opened before the restriction keeps write and truncate rights after it; the area start must hold no writable descriptor it does not mean to pass in. | [`area-open-fds-at-restrict`](design-area-open-fds-at-restrict.md) |  | 1h<br>1h | process |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Inside the area Go is denied its telemetry file under ~/.config/go**<br>• Set GOTELEMETRY=off in the area environment, or grant nothing and let the denial stand. | [`area-go-telemetry`](design-area-go-telemetry.md) |  | 1h<br>1h | shuttle |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 3d<br>2h | tools |

## [P0 Root: entries under no project](project-root.md) (22)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Trial: a Landlock layout that keeps an area agent from changing what its next Claude session loads**<br>• Measure what Claude Code reads and writes in an account directory, and find the grant set or layout that stops an area agent swapping the settings.json and plugins links<br>• `darn: writer fable[high]` | [`area-account-dir-trial`](design-area-account-dir-trial.md) | darn · research | Code-Bouncer | neve | `B [2]` | 57m<br>57m | claude |
| T6 | **At full the arbiter rules closed-scope decision findings and grants one extra round at the hard cap** | [`full-arbiter-rulings`](design-full-arbiter-rulings.md)<br>[Sketch](decision-full-arbiter-rulings.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | arbiter, burler, loom, shed, stencil, batten |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A tackler hand-back goes to the arbiter before the orch, with a recommended option first** | [`full-tackler-arbiter`](design-full-tackler-arbiter.md)<br>[Sketch](decision-full-tackler-arbiter.md) | darn · light | T6 |  |  | 1h<br>1h | arbiter, shed, loom, stencil |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **At full lym re-runs once a landing halted on a transient kind** | [`full-landing-rerun`](design-full-landing-rerun.md)<br>[Sketch](decision-full-landing-rerun.md) | darn · light | T9 |  |  | 1h<br>1h | landing, shed |

### Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Reading a long gate target list still costs the second symptom of issue #394** | [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md) | darn · light | T20<br>T21 |  |  | 1h<br>45m | gate |
| T12 | **A stop that waits for a human is a knock-off, and the orch takes the calls full gives it** | [`full-knock-off`](design-full-knock-off.md)<br>[Sketch](decision-full-knock-off.md) | darn · solid | T10<br>T11<br>T16<br>T20<br>T21 |  |  | 1h<br>45m | dobby, slack, creel, report, orch, heddle, shed, burler, config, stencil, docs |

### Layer G (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Slack carries only lines that ask the operator to act, never release or other status lines** | [`slack-action-lines-only`](design-slack-action-lines-only.md) | darn · light | T12 |  |  | 44m<br>44m | orch, slack, stencil |
| T7 | **A cold triage agent turns a batch of covered notes into darn tasks under full autonomy**<br>• Under full autonomy, the dobby starts a cold one-shot agent with a fitted model, such as Sonnet for bug notes, to bundle a triage batch into darn tasks, instead of waking the orch. | [`full-triage-agent`](design-full-triage-agent.md) | motif | T12 |  |  | 1h<br>1h | dobby, board, orch |
| T13 | **Measure farm run time before and after the shared build store** | [`farm-build-store-timing`](design-farm-build-store-timing.md) | darn · research | T20<br>T21<br>T2 |  |  | 1h<br>45m | farm, gate |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Farm: a refused build rerun turns void after the build, and two hubs replace each other's farm server** | [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md) | darn · solid | T14<br>T15<br>T17<br>T18<br>T19<br>T21<br>T2<br>T13 |  |  | 1h<br>0m | farm, gate |

### Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) | darn · light | T14<br>T15<br>T17<br>T18<br>T19<br>T21<br>T2<br>T13<br>T3 |  |  | 1h<br>0m | gate |

### Layer J (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light | T14<br>T15<br>T17<br>T18<br>T19<br>T21<br>T2<br>T13<br>T3<br>T22 |  |  | 1h<br>0m | gate |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **The piecer: a cold agent per run notice or chase at full, and the orch's seating of calls** | [`full-piecer`](design-full-piecer.md)<br>[Sketch](decision-full-piecer.md) | darn · light | T9 |  |  | 1h<br>1h | dobby, orch, stencil, shuttle, docs |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1d | shuttle |

### Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 2h<br>1h | farm, gate, testkit, dotnet |
| B7 |  | **lym report landed --extract spins at full CPU and writes nothing** | [`report-landed-extract-hangs`](design-report-landed-extract-hangs.md) |  | 1h<br>1h | report |
| B8 |  | **lym config --set key="" stores two quote characters instead of an empty value** | [`config-set-empty-string-quotes`](design-config-set-empty-string-quotes.md) |  | 34m<br>34m | cli |
| B9 |  | **lym gate test refuses every call when the hub declares no gate.tiers.tier0** | [`gate-test-refuses-without-tier0`](design-gate-test-refuses-without-tier0.md) |  | 1m<br>1m | gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Wait: quarry tags v0.5.0 with its Python glyph alphabet** | [`quarry-v050-tagged`](design-quarry-v050-tagged.md) |  | 45m<br>45m | quarry |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |
| F2 |  | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) |  | 19m<br>19m | claude, shuttle |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **A rendered digest.md of important events, report counts of wakes and slow settles, and a skip flag on notes** | [`full-digest-skip`](design-full-digest-skip.md)<br>[Sketch](decision-full-digest-skip.md) |  | 1h<br>1h | report, board, dobby, docs |
