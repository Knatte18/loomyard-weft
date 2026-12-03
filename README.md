# Board

Rendered 2026-12-03 18:52 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **on** | **off** | _next_ (machine) | **16** | **auto** | **auto** | `16` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (5)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 5h · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **dotnet does not start on the farm: Permission denied**<br>• A .NET tier on the farm exits 127 with sh: dotnet: Permission denied | [`farm-dotnet-exec-denied`](design-farm-dotnet-exec-denied.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>57m | farm, dotnet |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Time a .NET tier on the farm against a local run** | [`farm-dotnet-timing`](design-farm-dotnet-timing.md) | darn · docs | T5 |  |  | 51m<br>29m | farm, dotnet |
| T6 | **A test runs a .NET tier through a root-mode farm server** | [`farm-rootmode-dotnet-test`](design-farm-rootmode-dotnet-test.md) | darn · light | T5 |  |  | 41m<br>29m | farm, dotnet, testkit |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | darn · solid | T1 |  |  | 7h<br>29m | farm, dotnet |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid | T1<br>T7<br>T8 |  |  | 37m<br>29m | gate, farm |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (11)

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

### Running (10)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Gate names the farm host and keeps missing-tool skips off green** | [`gate-findings-name-farm-host`](design-gate-findings-name-farm-host.md) | darn · solid | landing · Finalize | neve | `A [1]` | 59m<br>58m | gate, farm, dotnet, loom |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 59m<br>26m | loom, lint, gate |
| T8 | **The --host farm stays-local notice: claim matches code, line tested** | [`stays-local-claim-and-test`](design-stays-local-claim-and-test.md) | darn · light | landing · Finalize | neve | `A [1]` | 37m<br>26m | gate, farm |
| T10 | **Flaky: shuttleengine concurrent sends beside a gated re-prompt** | [`flake-shuttle-concurrent-sends`](design-flake-shuttle-concurrent-sends.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 37m<br>26m | shuttle |
| T11 | **Flaky: loomcli RecordSeedStuck resume runs Discussion (Tapestry)** | [`flake-loomcli-recordseed-stuck`](design-flake-loomcli-recordseed-stuck.md) | darn · light | landing · Finalize | neve | `A [1]` | 37m<br>26m | loom |
| T12 | **beam status -vv reads the dobby's saved listing, so it measures nothing about run listing** | [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md) | darn · light | Darn-Write | neve | `A [1]` | 59m<br>28m | dobby, cli |
| T13 | **A run claim blocks when another run start holds the board lock** | [`claim-push-lock-blocks-start`](design-claim-push-lock-blocks-start.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 59m<br>28m | batten, board |
| T15 | **A tmux recording run without --host local fails with a misleading no-such-file error** | [`tmux-record-host-local`](design-tmux-record-host-local.md) | darn · light | Code-Bouncer | neve | `B [2]` | 1h<br>28m | testkit, gate, farm |
| T18 | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 11h<br>15m | board, testkit |
| T19 | **A plain worktree tier run can be placed on the farm** | [`farmbar-plain-worktree`](design-farmbar-plain-worktree.md) | darn · light | starting · Seed-IDE | neve |  | 20m<br>15m | gate, farm |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Admission spends a five-hour window from its start** | [`pacing-front-load-window`](design-pacing-front-load-window.md) | darn · solid |  | 1 |  | 0m<br>0m | claude |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | Plan-Write | neve | `A [1]` | 7d<br>26m | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 7d<br>2d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>6h | tools |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Full autonomy: the orch releases every buildable note, not only triaged bugs** | [`full-auto-releases-all-notes`](design-full-auto-releases-all-notes.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 28m<br>28m | docs |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 8h<br>8h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>4h | shuttle |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 13m<br>13m | board |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 10h<br>10h | claude |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 13m<br>13m | dobby |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 11h<br>1h | claude, shuttle |
