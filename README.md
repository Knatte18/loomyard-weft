# Board

Rendered 2026-12-05 17:01 UTC; every age below is as of then.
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

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (9)

[`python`](design-python.md) · Age 6h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A run strips the outputs of a Jupyter notebook the operator asked it to edit** | [`notebook-strip-outputs`](design-notebook-strip-outputs.md) | darn · solid | Code-Bouncer | neve | `B [2]` | 1h<br>53m | gate, landing |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Language table, part 1: the table, and the gate, build cache, shell guard and landing reading it** | [`language-table-gate`](design-language-table-gate.md) | darn · solid | T23 |  |  | 2h<br>2h | gate, config, landing, process, pattern, heddle, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Language table, part 2: the farm's toolchain and dependency seams read the rows** | [`language-table-farm`](design-language-table-farm.md) | darn · solid | T5 |  |  | 2h<br>2h | farm, docs |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Language table, part 3: plan checks, citations and loom fmt read the rows, and a literal scan** | [`language-table-plan`](design-language-table-plan.md) | darn · solid | T26 |  |  | 2h<br>2h | parsers, loom, webster, stencil, docs, quarry |

### Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file** | [`python-red-first`](design-python-red-first.md)<br>[Sketch](decision-python-red-first.md) | jacquard · lean |  |  |  | 4h<br>4h | gate |
| T18 | `draft` **The python farm toolchain, and a local run for any worktree toolchain the farm does not hold** | [`python-farm-toolchain`](design-python-farm-toolchain.md)<br>[Sketch](decision-python-farm-toolchain.md) | jacquard · lean | T17 |  |  | 4h<br>4h | farm, gate |
| T19 | `draft` **A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language** | [`python-farm-deps`](design-python-farm-deps.md)<br>[Sketch](decision-python-farm-deps.md) | jacquard · lean | T18 |  |  | 4h<br>4h | farm, gate, docs |
| T20 | `draft` **docs/python-hub.md and the python lines of docs/gate-farm.md** | [`python-hub-docs`](design-python-hub-docs.md)<br>[Sketch](decision-python-hub-docs.md) | darn · docs | T19 |  |  | 4h<br>4h | docs |
| T21 | `draft` **Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope** | [`python-plan-glyphs`](design-python-plan-glyphs.md)<br>[Sketch](decision-python-plan-glyphs.md) | jacquard · lean | T19 |  |  | 4h<br>4h | quarry, parsers, loom, webster, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (3)

[`autonomy`](design-autonomy.md) · Age 3h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A stop that waits for a human is a knock-off, and the orch takes the calls full gives it** | [`full-knock-off`](design-full-knock-off.md)<br>[Sketch](decision-full-knock-off.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 5h<br>3h | dobby, slack, creel, report, orch, heddle, shed, burler, config, stencil, docs |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Slack carries only lines that ask the operator to act, never release or other status lines** | [`slack-action-lines-only`](design-slack-action-lines-only.md) | darn · light | T12 |  |  | 4h<br>3h | orch, slack, stencil |
| T7 | **A cold triage agent turns a batch of covered notes into darn tasks under full autonomy**<br>• Under full autonomy, the dobby starts a cold one-shot agent with a fitted model, such as Sonnet for bug notes, to bundle a triage batch into darn tasks, instead of waking the orch. | [`full-triage-agent`](design-full-triage-agent.md) | motif | T12 |  |  | 5h<br>3h | dobby, board, orch |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (7)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Prove on Neve the Landlock port rule, the UDP refusal, a logging proxy and per-session folders** | [`area-access-probes`](design-area-access-probes.md) | darn · research | Darn-Write | neve | `B [2]` | 14m<br>14m | cwd, process |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | `draft` **Inside an area, three relay starts skip the creel daemon start** | [`area-relay-daemon-start`](design-area-relay-daemon-start.md) | darn · light | T12 |  |  | 6h<br>5h | slack, creel, orch, dobby |

### Features (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F3 |  | **Each session reads and writes only the folders its role needs** | [`area-session-folders`](design-area-session-folders.md) |  | 15m<br>15m | cwd, shuttle |
| F4 |  | **An area's only way to the network is one logging local proxy** | [`area-net-proxy-exit`](design-area-net-proxy-exit.md) |  | 15m<br>15m | cwd, process |
| F5 |  | **Hooks log every web search and fetch with its session and run** | [`area-web-hook-log`](design-area-web-hook-log.md) |  | 15m<br>15m | shuttle, claude |
| F6 |  | **Only the roles that need it get web search and fetch** | [`area-web-per-role`](design-area-web-per-role.md) |  | 15m<br>15m | shuttle, claude |
| F7 |  | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) |  | 15m<br>15m | cwd, docs |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Cap the piecer session's context at its launch** | [`piecer-context-cap`](design-piecer-context-cap.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | dobby, shuttle |
| T10 | **A window placed inside an area does not move** | [`area-window-placement-off`](design-area-window-placement-off.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | termwindow |
| T13 | **Leaving the orch with Ctrl+C twice ends only the orch, and bringing it back is awkward** | [`orch-exit-stops-or-relaunches`](design-orch-exit-stops-or-relaunches.md) | darn · solid | landing · Finalize | neve | `B [2]` | 3h<br>52m | orch, reed |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T23 | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) | darn · light |  | 1 |  | 5h<br>3h | gate |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **A resumed orch session gets the role and note injection again** | [`orch-resume-skips-role-inject`](design-orch-resume-skips-role-inject.md) | darn · light | T13 |  |  | 47m<br>47m | orch, shuttle |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **TestConfigOverRealHub board --set case fails now and then in a landing gate** | [`configcli-board-set-flake`](design-configcli-board-set-flake.md) | darn · light | T5 |  |  | 27m<br>10m | config |
| T11 | **Spawn an agent only when its expected usage fits the account window before the limit** | [`spawn-fits-window`](design-spawn-fits-window.md) | darn · solid | T6<br>T14 |  |  | 4h<br>10m | claude, shuttle |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **farmserve TestUpdate active-run case fails now and then in a landing gate** | [`farmserve-update-grant-flake`](design-farmserve-update-grant-flake.md) | darn · light | T26 |  |  | 28m<br>10m | farm |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Pair and start the farm without root SSH on the farm machine** | [`farm-ssh-without-root`](design-farm-ssh-without-root.md) | darn · solid | T2<br>T26<br>T5<br>T23 |  |  | 1h<br>5m | farm, gate |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2d | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T22 | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) |  | 5h<br>3h | gate |
