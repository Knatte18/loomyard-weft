# Board

Rendered 2026-12-03 13:37 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **on** | **off** | **off** | **7** | **auto** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on, listening at 0.0.0.0:45027 |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |
| `A [1]` | 5h absent · 7d 39% used, resets Dec 9 13:00 UTC, read 0m ago, forecast 61% |
| `B [2]` | 5h 17% used, resets Dec 3 17:30 UTC, read 0m ago, forecast 111% · 7d 27% used, resets Dec 9 16:00 UTC, read 0m ago, forecast 61% |
| Fresh session's account | `A [1]`: admits the session; total 0.43: weekly_spend 0.43 × 1, window_room 0 × 1 |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (3)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 16m · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | `draft` **Farm test over a C# fixture with NuGet packages**<br>• A C# fixture with NuGet references runs a gate tier through a test farm, checked against a local run | [`farm-dotnet-nuget-fixture`](design-farm-dotnet-nuget-fixture.md) | darn | T13 |  |  | 16m<br>0m | farm, dotnet, testkit |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Trial: lym-csharp gate tier on the farm against a local run**<br>• A real .NET hub runs a gate tier on Septim farm, measured against local | [`farm-dotnet-live-trial`](design-farm-dotnet-live-trial.md) | T13 |  | 16m<br>16m | farm, dotnet |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | T13<br>R1 |  | 2h<br>15m | farm, dotnet |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (2)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 5d · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy** | [`hub-event-writers`](design-hub-event-writers.md)<br>[Sketch](decision-hub-event-writers.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 20h<br>20h | config, reconcile, dobby, loom, tender, shed, creel, batten, orch, heddle |
| T11 | **lym report digest renders a span of the hub event record as a short summary grouped by entry** | [`hub-event-digest`](design-hub-event-digest.md)<br>[Sketch](decision-hub-event-digest.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 20h<br>20h | report |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (7)

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | landing · Finalize | neve | `B [2]` | 3d<br>1d | fabric, batten, dobby |

### Draft (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **One run's detached HEAD stops the dobby's catch-up for the hub** | [`dobby-catchup-detached-head`](design-dobby-catchup-detached-head.md) | darn | T10 |  |  | 1h<br>0m | dobby, fabric |
| T6 | `draft` **Batten notice hold misses an arbiter still starting** | [`batten-notice-strandless-arbiter`](design-batten-notice-strandless-arbiter.md) | darn |  |  |  | 1h<br>0m | batten, arbiter |
| T7 | `draft` **Pair removal mistakes a colleague branch ending in the slug for the pair own**<br>• inspectPair should tell a colleague branch knut/<slug> from the pair warp branch | [`fabric-colleague-branch-slug`](design-fabric-colleague-branch-slug.md) | darn | T25 |  |  | 31m<br>0m | fabric |
| T8 | `draft` **Under full autonomy the orch triages and releases bug fixes itself** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) | darn | T10 |  |  | 1h<br>0m | orch, dobby, board |
| T9 | `draft` **Reed status line button that sets the autonomy level** | [`reed-autonomy-button`](design-reed-autonomy-button.md) | darn |  |  |  | 1h<br>0m | reed, config |
| T12 | `draft` **lym stops typing /color into the sessions it starts** | [`drop-session-color`](design-drop-session-color.md) | darn |  |  |  | 56m<br>0m | shuttle, orch |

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
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 1d<br>1h | tools |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (1)

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) | darn | landing · Finalize | neve | `A [1]` | 1d<br>5h | farm, dotnet |

## [P0 Root: entries under no project](project-root.md) (17)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Every research report opens with a metadata and outcome preamble** | [`research-report-preamble`](design-research-report-preamble.md) | darn · light | Code-Bouncer | neve | `B [2]` | 2h<br>2h | docs, darn, stencil, pattern, board |
| T2 | **gatecli: broad flow tests in place of narrow ones**<br>• Cut internal/gatecli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-gatecli`](design-broad-tests-gatecli.md) | darn | Darn-Write | neve | `A [1]` | 21m<br>21m | gate, testkit |
| T3 | **README account rows: one line per window, short** | [`readme-account-two-lines`](design-readme-account-two-lines.md) | sampler | Sampler-Session | neve | `B [2]` | 1h<br>1h | board, claude |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **loomcli: broad flow tests in place of narrow ones**<br>• Cut internal/loomcli tier1 time with fabricengine-style broad tests, measured before and after | [`broad-tests-loomcli`](design-broad-tests-loomcli.md) | darn |  | 1 |  | 21m<br>21m | loom, testkit |

### Draft (6)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | `draft` **reedengine: broad flow tests in place of narrow ones** | [`broad-tests-reedengine`](design-broad-tests-reedengine.md) | darn | T2<br>T4<br>T9 |  |  | 0m<br>0m | testkit, reed |
| T18 | `draft` **reedcli: broad flow tests in place of narrow ones** | [`broad-tests-reedcli`](design-broad-tests-reedcli.md) | darn | T2<br>T4<br>T9 |  |  | 0m<br>0m | testkit, reed |
| T19 | `draft` **fabriccli: broad flow tests in place of narrow ones** | [`broad-tests-fabriccli`](design-broad-tests-fabriccli.md) | darn | T2<br>T4<br>T25 |  |  | 0m<br>0m | testkit, fabric |
| T20 | `draft` **pairteardown: broad flow tests in place of narrow ones** | [`broad-tests-pairteardown`](design-broad-tests-pairteardown.md) | darn | T2<br>T4<br>T7 |  |  | 0m<br>0m | testkit, fabric |
| T21 | `draft` **hubreconcile: broad flow tests in place of narrow ones** | [`broad-tests-hubreconcile`](design-broad-tests-hubreconcile.md) | darn | T2<br>T4 |  |  | 0m<br>0m | testkit, reconcile |
| T22 | `draft` **farmlisten: broad flow tests in place of narrow ones** | [`broad-tests-farmlisten`](design-broad-tests-farmlisten.md) | darn |  |  |  | 0m<br>0m | testkit, farm |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3h<br>3h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 6h<br>5h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 4h<br>4h | claude |
| E8 |  | **Broad flow tests for the packages exempt from the test time budget**<br>• Give the slow packages fabricengine’s cut: narrow tests become a few broad flow tests, rules become tier-0 table rows | [`broad-tests-slow-packages`](design-broad-tests-slow-packages.md) |  |  | 23m<br>21m | testkit, gate, loom, reed, fabric, reconcile, farm |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 6h<br>6h | claude, shuttle |
