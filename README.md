# Board

Rendered 2026-12-04 06:38 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **on** | **off** | _next_ (machine) | **8** | **auto** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (6)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 17h · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Time a .NET tier on the farm against a local run** | [`farm-dotnet-timing`](design-farm-dotnet-timing.md) | darn · docs | landing · Finalize | neve | `B [2]` | 12h<br>12h | farm, dotnet |
| T6 | **A test runs a .NET tier through a root-mode farm server** | [`farm-rootmode-dotnet-test`](design-farm-rootmode-dotnet-test.md) | darn · light | landing · Finalize | neve | `A [1]` | 12h<br>12h | farm, dotnet, testkit |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Farm installs the system libraries .NET loads** | [`farm-dotnet-system-libs`](design-farm-dotnet-system-libs.md) | darn · solid |  | 2 |  | 16m<br>16m | farm, dotnet, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A test farm in root mode through a user namespace** | [`farm-rootmode-userns-test`](design-farm-rootmode-userns-test.md) | darn · solid | T6 |  |  | 10h<br>10h | farm, testkit, pattern, dotnet |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | darn · solid | T1<br>T8 |  |  | 19h<br>16m | farm, dotnet |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid | T1<br>T7 |  |  | 12h<br>12h | gate, farm |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (6)

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 11h<br>11h | landing, gate, pattern |
| T3 | **TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests fails on the upkeep gate**<br>• Test wants the run on farm neve but the gate reran it locally after a dotnet-missing skip | [`umask077-farm-test-host-check`](design-umask077-farm-test-host-check.md) | darn · light | landing · Finalize | neve | `B [2]` | 10h<br>10h | farm, gate, dotnet |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>12h | loom, lint, gate |
| T12 | **beam status -vv reads the dobby's saved listing, so it measures nothing about run listing** | [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md) | darn · light | Friction-Reflect | neve | `A [1]` | 12h<br>12h | dobby, cli |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Flaky: loomcli smoke status strand across driver seeds** | [`flake-loomcli-smoke-status`](design-flake-loomcli-smoke-status.md) | darn · light |  | 1 |  | 10h<br>10h | loom |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2 |  |  | 11h<br>11h | landing, farm, gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T20 | **Admission spends a five-hour window from its start** | [`pacing-front-load-window`](design-pacing-front-load-window.md) |  | 11h<br>11h | claude |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | Weave · Weaver | neve | `B [2]` | 7d<br>12h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 7d<br>2d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>18h | tools |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Full autonomy: the orch releases every buildable note, not only triaged bugs** | [`full-auto-releases-all-notes`](design-full-auto-releases-all-notes.md) | darn · light | landing · Finalize | neve | `B [2]` | 12h<br>12h | docs |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 20h<br>20h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>16h | shuttle |

### Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 11h<br>11h | board |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 21h<br>21h | claude |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 11h<br>11h | dobby |
