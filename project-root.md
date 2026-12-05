# P0 Root: entries under no project

Rendered 2026-12-05 12:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Trial: a Landlock layout that keeps an area agent from changing what its next Claude session loads**<br>• Measure what Claude Code reads and writes in an account directory, and find the grant set or layout that stops an area agent swapping the settings.json and plugins links<br>• `darn: writer fable[high]` | [`area-account-dir-trial`](design-area-account-dir-trial.md) | darn · research | Darn-Write | neve | `A [1]` | 23m<br>23m | claude |
| T6 | **At full the arbiter rules closed-scope decision findings and grants one extra round at the hard cap** | [`full-arbiter-rulings`](design-full-arbiter-rulings.md)<br>[Sketch](decision-full-arbiter-rulings.md) | darn · light | starting · Worktree-Create | neve |  | 38m<br>38m | arbiter, burler, loom, shed, stencil, batten |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A rendered digest.md of important events, report counts of wakes and slow settles, and a skip flag on notes** | [`full-digest-skip`](design-full-digest-skip.md)<br>[Sketch](decision-full-digest-skip.md) | darn · light |  | 1 |  | 38m<br>38m | report, board, dobby, docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A tackler hand-back goes to the arbiter before the orch, with a recommended option first** | [`full-tackler-arbiter`](design-full-tackler-arbiter.md)<br>[Sketch](decision-full-tackler-arbiter.md) | darn · light | T6 |  |  | 38m<br>38m | arbiter, shed, loom, stencil |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **At full lym re-runs once a landing halted on a transient kind** | [`full-landing-rerun`](design-full-landing-rerun.md)<br>[Sketch](decision-full-landing-rerun.md) | darn · light | T9 |  |  | 38m<br>38m | landing, shed |

## Layer F (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Reading a long gate target list still costs the second symptom of issue #394** | [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md) | darn · light | T20<br>T21 |  |  | 1h<br>12m | gate |
| T12 | **A stop that waits for a human is a knock-off, and the orch takes the calls full gives it** | [`full-knock-off`](design-full-knock-off.md)<br>[Sketch](decision-full-knock-off.md) | darn · solid | T10<br>T11<br>T16<br>T20<br>T21 |  |  | 38m<br>12m | dobby, slack, creel, report, orch, heddle, shed, burler, config, stencil, docs |

## Layer G (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Slack carries only lines that ask the operator to act, never release or other status lines** | [`slack-action-lines-only`](design-slack-action-lines-only.md) | darn · light | T12 |  |  | 11m<br>11m | orch, slack, stencil |
| T7 | **A cold triage agent turns a batch of covered notes into darn tasks under full autonomy**<br>• Under full autonomy, the dobby starts a cold one-shot agent with a fitted model, such as Sonnet for bug notes, to bundle a triage batch into darn tasks, instead of waking the orch. | [`full-triage-agent`](design-full-triage-agent.md) | motif | T12 |  |  | 1h<br>38m | dobby, board, orch |
| T13 | **Measure farm run time before and after the shared build store** | [`farm-build-store-timing`](design-farm-build-store-timing.md) | darn · research | T20<br>T21<br>T2 |  |  | 1h<br>12m | farm, gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **The piecer: a cold agent per run notice or chase at full, and the orch's seating of calls** | [`full-piecer`](design-full-piecer.md)<br>[Sketch](decision-full-piecer.md) | darn · light | T5<br>T9 |  |  | 38m<br>38m | dobby, orch, stencil, shuttle, docs |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 2d<br>2d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1d | shuttle |

## Bugs (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Root-mode .NET farm test fails on septim: newuidmap may not write uid_map** | [`farm-rootmode-uidmap-refused`](design-farm-rootmode-uidmap-refused.md) |  | 2h<br>27m | farm, gate, testkit, dotnet |
| B3 |  | **Eleven TestArea subtests in internal/areacli failed a landing gate and passed on a second run** | [`areacli-testarea-landing-flake`](design-areacli-testarea-landing-flake.md) |  | 1h<br>1h | gate |
| B4 |  | **TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld and TestAcquireWithin failed a landing gate and passed on a second run** | [`gateslot-kwinplace-landing-flake`](design-gateslot-kwinplace-landing-flake.md) |  | 1h<br>1h | gate |
| B5 |  | **A build refusal rerun on local slots turns void after buildDone, so a later SharedBuild tier runs without its build** | [`farm-rerun-void-skips-build`](design-farm-rerun-void-skips-build.md) |  | 26m<br>26m | gate, farm |
| B6 |  | **Two hubs paired with one farm under different gate.farm.slots replace each other's server** | [`farm-hubs-slots-replace-server`](design-farm-hubs-slots-replace-server.md) |  | 26m<br>26m | farm, gate |
| B7 |  | **lym report landed --extract spins at full CPU and writes nothing** | [`report-landed-extract-hangs`](design-report-landed-extract-hangs.md) |  | 26m<br>26m | report |
| B8 |  | **lym config --set key="" stores two quote characters instead of an empty value** | [`config-set-empty-string-quotes`](design-config-set-empty-string-quotes.md) |  | 0m<br>0m | cli |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Wait: quarry tags v0.5.0 with its Python glyph alphabet** | [`quarry-v050-tagged`](design-quarry-v050-tagged.md) |  | 11m<br>11m | quarry |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 1d<br>1d | farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **At full the dobby batches landings and lym settles into one report mail to the orch** | [`full-wake-flush`](design-full-wake-flush.md)<br>[Sketch](decision-full-wake-flush.md) |  | 38m<br>38m | dobby, orch, config, cwd, docs |
