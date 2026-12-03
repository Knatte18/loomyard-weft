# Board

Rendered 2026-12-03 15:22 UTC; every age below is as of then.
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
| `A [1]` | 5h absent |
|  | 7d 44% · read 0m ago · forecast 60% · resets in 5d 21h (Dec 9 13:00 UTC) |
| `B [2]` | 5h 52% · read 0m ago · forecast 94% · resets in 2h 7m (Dec 3 17:30 UTC) |
|  | 7d 31% · read 0m ago · forecast 41% · resets in 6d (Dec 9 16:00 UTC) |
| Fresh session's account | `A [1]`: admits the session; total 0.4: weekly_spend 0.4 × 1, window_room 0 × 1 |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (3)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 2h · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Farm test over a C# fixture with NuGet packages**<br>• A C# fixture with NuGet references runs a gate tier through a test farm, checked against a local run | [`farm-dotnet-nuget-fixture`](design-farm-dotnet-nuget-fixture.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>1h | farm, dotnet, testkit |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Trial: lym-csharp gate tier on the farm against a local run**<br>• A real .NET hub runs a gate tier on Septim farm, measured against local | [`farm-dotnet-live-trial`](design-farm-dotnet-live-trial.md) |  | 2h<br>1h | farm, dotnet |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | R1 |  | 4h<br>1h | farm, dotnet |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (4)

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) | darn | landing · Finalize | neve | `A [1]` | 3h<br>1h | dobby, fabric |
| T7 | **Fabric: colleague-branch slug fix, and broad flow tests in fabriccli and pairteardown** | [`fabric-slug-and-broad-tests`](design-fabric-slug-and-broad-tests.md) | darn | Darn-Write | neve | `A [1]` | 2h<br>1h | fabric, testkit |
| T9 | **Reed: autonomy button, and broad flow tests in reedengine and reedcli** | [`reed-button-and-broad-tests`](design-reed-button-and-broad-tests.md) | darn | Darn-Write | neve | `A [1]` | 3h<br>1h | reed, config, testkit |
| T18 | **Fixes: gate test in a plain worktree, slow report landed, drift judge guard, lost local config overrides** | [`gate-report-drift-config-fixes`](design-gate-report-drift-config-fixes.md) | darn | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | gate, report, drift, config |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 7d<br>2d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 7d<br>2d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>3h | tools |

## [P0 Root: entries under no project](project-root.md) (15)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A window opened with placement next stays on the active desktop** | [`kwin-window-not-placed`](design-kwin-window-not-placed.md) | darn | Darn-Write | neve | `A [1]` | 1h<br>39m | reed, termwindow |
| T17 | **hubreconcile and farmlisten: broad flow tests in place of narrow ones** | [`broad-tests-reconcile-farm`](design-broad-tests-reconcile-farm.md) | darn | Code-Burler-Review | neve | `A [1]` | 1h<br>1h | testkit, reconcile, farm |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Board README publishes the farm address and account usage**<br>• The rendered board README in a public Bolt repo shows the farm listen address and per-machine details | [`readme-public-machine-details`](design-readme-public-machine-details.md) | darn |  | 1 |  | 23m<br>8m | board, farm |
| T3 | **Hub event record pushes local config values to Bolt**<br>• Config events copy machine and local layer values into the pushed Bolt record | [`event-record-local-config-values`](design-event-record-local-config-values.md) | darn |  | 2 |  | 23m<br>8m | config, report |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 5h<br>4h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1h | shuttle |

### Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Digest keeps a merged note apart from the task it joined**<br>• lym report digest shows a note folded in by board merge as its own group | [`digest-merge-joins-groups`](design-digest-merge-joins-groups.md) |  | 8m<br>8m | report |
| B2 |  | **farmserve refusal-lift test fails once under load and passes on rerun** | [`farmserve-refusal-lift-flaky`](design-farmserve-refusal-lift-flaky.md) |  | 1h<br>1h | farm, testkit |
| B3 |  | **Digest shows reused handles for gone entries**<br>• lym report digest heads a removed entry by a handle another entry now holds | [`digest-stale-handles`](design-digest-stale-handles.md) |  | 8m<br>8m | report |

### Enhancements (5)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 8h<br>6h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 6h<br>6h | claude |
| E5 |  | **Tier0 table tests for the landing batch take and bisect rules**<br>• The landing batch take and bisect rules have no tier0 table tests; the judge rule is built | [`landingshed-batch-rule-tests`](design-landingshed-batch-rule-tests.md) |  |  | 1h<br>24m | landing |
| E6 |  | **Settable waits in the farm subprocesses for gatecli tests**<br>• gatecli farm flow tests sit out real waits in the farm subprocesses that no test seam reaches | [`gatecli-farm-flow-waits`](design-gatecli-farm-flow-waits.md) |  |  | 8m<br>8m | gate, farm |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 7h<br>7h | claude, shuttle |
