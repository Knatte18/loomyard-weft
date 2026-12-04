# Board

Rendered 2026-12-04 11:56 UTC; every age below is as of then.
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

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (0)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 22h · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (0)

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Prove the closed area on a Landlock ABI 9 kernel** | [`area-abi9-proof`](design-area-abi9-proof.md) | darn |  |  |  | 4h<br>4h | reed, process, cli, pattern |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T11 |  |  | 7d<br>4h | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>1h | tools |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A --host farm call falls back while septim reconnects minutes later** | [`farm-connect-gap-fallback`](design-farm-connect-gap-fallback.md) | darn | Darn-Write | neve | `B [2]` | 8m<br>8m | farm, gate |
| T3 | **Autonomy levels off, halts and full decided by one settlement table, and triage cadence per beam** | [`autonomy-table`](design-autonomy-table.md)<br>[Sketch](decision-autonomy-table.md) | jacquard · solid | Weave · Weaver | neve | `B [2]` | 3h<br>3h | orch, dobby, config, reconcile, arbiter, loom, shed, cwd, board, reed, slack, batten, testkit, heddle, docs, pattern |
| T8 | **Test farm servers share one toolchain per test binary** | [`gatecli-farm-shared-toolchain`](design-gatecli-farm-shared-toolchain.md) | darn | Darn-Write | neve | `B [2]` | 2h<br>56m | gate, farm, testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Farm gate reports a Go compiler segfault on septim as an ordinary tier1 failure** | [`farm-compiler-crash-as-failure`](design-farm-compiler-crash-as-failure.md) | darn |  | 1 |  | 43m<br>43m | gate, farm |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1d<br>1d | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>21h | shuttle |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  | 17h<br>17h | board |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  | 17h<br>17h | dobby |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Wake a sleeping farm machine before a farm call falls back** | [`farm-wake-on-lan`](design-farm-wake-on-lan.md) |  | 0m<br>0m | farm, gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **A run can require a whole tier2 farm run that no run agent is allowed to make** | [`run-agent-whole-tmux-tier-proof`](design-run-agent-whole-tmux-tier-proof.md) |  | 44m<br>44m | gate, farm, loom, burler |
