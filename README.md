# Board

Rendered 2026-12-04 07:52 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | _next_ (machine) | **8** | **auto** | **auto** | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | darn `light`, jacquard `solid`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Farm proven on C# code with NuGet packages](project-farm-dotnet-proof.md) (5)

[`farm-dotnet-proof`](design-farm-dotnet-proof.md) · Age 18h · Owner `neve`

A .NET hub with NuGet packages runs its gate tiers on the farm with the same results as locally

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **A test farm in root mode through a user namespace** | [`farm-rootmode-userns-test`](design-farm-rootmode-userns-test.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 11h<br>11h | farm, testkit, pattern, dotnet |
| T8 | **Farm installs the system libraries .NET loads** | [`farm-dotnet-system-libs`](design-farm-dotnet-system-libs.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | farm, dotnet, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate shells set only the soft core-file limit**<br>• ulimit -c 0 sets the hard limit too, which namespace-root farm servers cannot raise | [`gate-core-limit-soft`](design-gate-core-limit-soft.md) | darn | T12<br>T5 |  |  | 17m<br>17m | gate, farm |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | darn · solid | T8 |  |  | 20h<br>1h | farm, dotnet |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A shared_build tier runs on the farm** | [`farm-shared-build-tier`](design-farm-shared-build-tier.md) | darn · solid | T7 |  |  | 13h<br>13h | gate, farm |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (5)

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>12h | landing, gate, pattern |
| T3 | **fabriccli and hubreconcile tests clone one shared hub**<br>• Clone scenarios cost 30–47 s each in tier2 | [`clone-tests-shared-hub`](design-clone-tests-shared-hub.md) | darn | landing · Finalize | neve | `B [2]` | 28m<br>28m | fabric, testkit |
| T12 | **Finalize gate tier runs never reach the farm**<br>• farmBar keeps landing verify local with no line; find the bar and log it | [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md) | darn | Darn-Write | neve | `B [2]` | 33m<br>33m | gate, farm, landing |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **gatecli farm tests share one started farm**<br>• Six farm tests cost ~425 s of tier2 test time | [`gatecli-farm-tests-cost`](design-gatecli-farm-tests-cost.md) | darn | T12 |  |  | 28m<br>28m | gate, farm, testkit |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2<br>T12 |  |  | 12h<br>33m | landing, farm, gate |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T11 | **Agents file no notes asking to record a case later**<br>• A rebuilt stand-in stays; no note waits on a live session to record it | [`no-record-later-notes`](design-no-record-later-notes.md) |  | 1h<br>1h | pattern, docs |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | Weave · Weaver | neve | `B [2]` | 7d<br>13h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 7d<br>2d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>19h | tools |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Autonomy levels with clear lym-level rules, and triage cadence per beam**<br>• Rename on/full so each says what it allows; one table in lym decides each level; triage immediate or batch per beam | [`autonomy-levels-rules`](design-autonomy-levels-rules.md) | motif | Discussion-Burler-Review | neve | `B [2]` | 16m<br>16m | orch, dobby, heddle, board, docs |
| T13 | **A parked entry that lym refuses to release** | [`board-parked-entry`](design-board-parked-entry.md) | darn | starting · Worktree-Create | neve |  | 4m<br>4m | board, dobby |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Four tests fail only on a farm landing tier** | [`farm-only-test-failures`](design-farm-only-test-failures.md) | darn |  | 1 |  | 1m<br>1m | farm, gate, testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Machine choice keeps whole Finalize tier2 runs off the farm**<br>• Read the new placement records to find why ChooseMachine picks this machine, then fix it | [`chooser-finalize-local-pick`](design-chooser-finalize-local-pick.md) | darn | T12 |  |  | 13m<br>13m | gate, farm |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 21h<br>21h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>17h | shuttle |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 13h<br>13h | board |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 13h<br>13h | dobby |
