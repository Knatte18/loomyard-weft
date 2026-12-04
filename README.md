# Board

Rendered 2026-12-04 12:44 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | _next_ (machine) | **6** | **A** | **auto** | `6` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 8d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Prove the closed area on a Landlock ABI 9 kernel** | [`area-abi9-proof`](design-area-abi9-proof.md) | darn |  |  |  | 4h<br>4h | reed, process, cli, pattern |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T11 |  |  | 8d<br>4h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>2h | tools |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A deliberate skip in a self-test sends every farm tier2 run back to Neve**<br>• The farm missing-program skip check counts llmkit TestClaude/neither_skips/inner, so tier2 landing verify reruns locally | [`farm-skip-selftest-fallback`](design-farm-skip-selftest-fallback.md) | darn · light | landing · Finalize | neve | `B [2]` | 12m<br>12m | gate, farm |
| T3 | **Autonomy levels off, halts and full decided by one settlement table, and triage cadence per beam** | [`autonomy-table`](design-autonomy-table.md)<br>[Sketch](decision-autonomy-table.md) | jacquard · solid | Weave · Weaver | neve | `B [2]` | 3h<br>3h | orch, dobby, config, reconcile, arbiter, loom, shed, cwd, board, reed, slack, batten, testkit, heddle, docs, pattern |
| T6 | **Farm gate reports a Go compiler segfault on septim as an ordinary tier1 failure** | [`farm-compiler-crash-as-failure`](design-farm-compiler-crash-as-failure.md) | darn | landing · Finalize | neve | `B [2]` | 1h<br>1h | gate, farm |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Two runs at Finalize on one parent verify one after another instead of as one batch**<br>• The parent lock holder verified alone while a run queued 3 s earlier waited for its own verify | [`landing-batch-misses-waiter`](design-landing-batch-misses-waiter.md) | darn · solid |  | 1 |  | 0m<br>0m | landing |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>1d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>22h | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 48m<br>23m | farm, gate |
