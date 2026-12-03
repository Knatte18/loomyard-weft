# Board

Rendered 2026-12-03 14:17 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **on** | **off** | _next_ (machine) | **7** | **auto** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on, listening at 0.0.0.0:45027 |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |
| `A [1]` | 5h absent · 7d 41% used, resets Dec 9 13:00 UTC, read 0m ago, forecast 49% |
| `B [2]` | 5h 26% used, resets Dec 3 17:30 UTC, read 0m ago, forecast 75% · 7d 28% used, resets Dec 9 16:00 UTC, read 0m ago, forecast 41% |
| Fresh session's account | `B [2]`: admits the session; total 3.13: weekly_spend 0.49 × 1, window_room 2.64 × 1 |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (3)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 56m · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Farm test over a C# fixture with NuGet packages**<br>• A C# fixture with NuGet references runs a gate tier through a test farm, checked against a local run | [`farm-dotnet-nuget-fixture`](design-farm-dotnet-nuget-fixture.md) | darn | Darn-Write | neve | `B [2]` | 56m<br>41m | farm, dotnet, testkit |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Trial: lym-csharp gate tier on the farm against a local run**<br>• A real .NET hub runs a gate tier on Septim farm, measured against local | [`farm-dotnet-live-trial`](design-farm-dotnet-live-trial.md) |  | 56m<br>9m | farm, dotnet |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | R1 |  | 3h<br>9m | farm, dotnet |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (1)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 5d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy** | [`hub-event-writers`](design-hub-event-writers.md)<br>[Sketch](decision-hub-event-writers.md) | darn · light | landing · Finalize | neve | `A [1]` | 21h<br>21h | config, reconcile, dobby, loom, tender, shed, creel, batten, orch, heddle |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (6)

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Shuttle: stop typing /color, and the rm guard judges only the rm arguments** | [`drop-session-color`](design-drop-session-color.md) | darn | Code-Burler-Review | neve | `A [1]` | 1h<br>38m | shuttle, orch |

### Layer A (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) | darn | T10 |  |  | 2h<br>38m | dobby, fabric |
| T7 | **Fabric: colleague-branch slug fix, and broad flow tests in fabriccli and pairteardown** | [`fabric-slug-and-broad-tests`](design-fabric-slug-and-broad-tests.md) | darn | T2<br>T4 |  |  | 1h<br>37m | fabric, testkit |
| T8 | **Instructions: under full autonomy the orch releases bug fixes itself; timed gate calls pin a host** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) | darn | T10 |  |  | 2h<br>38m | orch, dobby, board, stencil |
| T9 | **Reed: autonomy button, and broad flow tests in reedengine and reedcli** | [`reed-button-and-broad-tests`](design-reed-button-and-broad-tests.md) | darn | T2<br>T4 |  |  | 2h<br>37m | reed, config, testkit |
| T18 | **Fixes: gate test in a plain worktree, slow report landed, drift judge guard, lost local config overrides** | [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md) | darn | T2<br>T10 |  |  | 38m<br>37m | gate, report, drift, config |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **Batten notice holds for a starting arbiter, and arbiter marker writes and shuttle start returns are logged** | [`batten-notice-strandless-arbiter`](design-batten-notice-strandless-arbiter.md) |  | 2h<br>38m | batten, arbiter, shuttle |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 7d<br>1d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 7d<br>1d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 1d<br>2h | tools |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (0)

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (13)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **gatecli: broad flow tests in place of narrow ones**<br>• Cut internal/gatecli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-gatecli`](design-broad-tests-gatecli.md) | darn | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | gate, testkit |
| T3 | **README account rows: one line per window, short** | [`readme-account-two-lines`](design-readme-account-two-lines.md) | sampler | Sampler-Session | neve | `B [2]` | 1h<br>1h | board, claude |
| T4 | **loomcli: broad flow tests in place of narrow ones**<br>• Cut internal/loomcli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-loomcli`](design-broad-tests-loomcli.md) | darn | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | loom, testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **hubreconcile and farmlisten: broad flow tests in place of narrow ones** | [`broad-tests-reconcile-farm`](design-broad-tests-reconcile-farm.md) | darn | T2<br>T4 |  |  | 40m<br>37m | testkit, reconcile, farm |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 4h<br>3h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>9m | shuttle |

### Bugs (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A window opened with placement next stays on the active desktop** | [`kwin-window-not-placed`](design-kwin-window-not-placed.md) |  | 16m<br>16m | reed, termwindow |
| B2 |  | **farmserve refusal-lift test fails once under load and passes on rerun** | [`farmserve-refusal-lift-flaky`](design-farmserve-refusal-lift-flaky.md) |  | 8m<br>8m | farm, testkit |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 7h<br>5h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 5h<br>5h | claude |
| E5 |  | **Tier0 table tests for the landing batch rules**<br>• The landing batch take, judge and bisect rules are reached only by loomcli tier1 flows | [`landingshed-batch-rule-tests`](design-landingshed-batch-rule-tests.md) |  |  | 4m<br>4m | landing |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 6h<br>6h | claude, shuttle |
