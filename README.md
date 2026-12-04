# Board

Rendered 2026-12-04 08:13 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | **off** | _next_ (machine) | **6** | **auto** | **auto** | `6` |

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
| T5 | **A test farm in root mode through a user namespace** | [`farm-rootmode-userns-test`](design-farm-rootmode-userns-test.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>12h | farm, testkit, pattern, dotnet |
| T8 | **Farm installs the system libraries .NET loads** | [`farm-dotnet-system-libs`](design-farm-dotnet-system-libs.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | farm, dotnet, gate |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Gate shells set only the soft core-file limit**<br>• ulimit -c 0 sets the hard limit too, which namespace-root farm servers cannot raise | [`gate-core-limit-soft`](design-gate-core-limit-soft.md) | darn | T12<br>T5 |  |  | 39m<br>39m | gate, farm |
| T7 | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | darn · solid | T8 |  |  | 21h<br>1h | farm, dotnet |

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
| T3 | **fabriccli and hubreconcile tests clone one shared hub**<br>• Clone scenarios cost 30–47 s each in tier2 | [`clone-tests-shared-hub`](design-clone-tests-shared-hub.md) | darn | landing · Finalize | neve | `B [2]` | 50m<br>50m | fabric, testkit |
| T12 | **Finalize gate tier runs never reach the farm**<br>• farmBar keeps landing verify local with no line; find the bar and log it | [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md) | darn | Code-Burler-Review | neve | `A [1]` | 54m<br>54m | gate, farm, landing |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **gatecli farm tests share one started farm**<br>• Six farm tests cost ~425 s of tier2 test time | [`gatecli-farm-tests-cost`](design-gatecli-farm-tests-cost.md) | darn | T12 |  |  | 50m<br>50m | gate, farm, testkit |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2<br>T12 |  |  | 12h<br>54m | landing, farm, gate |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 7d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid | Weave · Weaver | neve | `A [1]` | 7d<br>13h | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | `draft` **Prove the closed area on a Landlock ABI 9 kernel** | [`area-abi9-proof`](design-area-abi9-proof.md) | darn | T14 |  |  | 19m<br>19m | reed, process, cli, pattern |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T11 |  |  | 7d<br>19m | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 2d<br>20h | tools |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **A parked entry that lym refuses to release** | [`board-parked-entry`](design-board-parked-entry.md) | darn | Code-Burler-Review | neve | `A [1]` | 25m<br>25m | board, dobby |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Every test passes on the farm as it does locally** | [`farm-only-test-failures`](design-farm-only-test-failures.md) | darn |  | 1 |  | 22m<br>10m | farm, gate, testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Machine choice keeps whole Finalize tier2 runs off the farm**<br>• Read the new placement records to find why ChooseMachine picks this machine, then fix it | [`chooser-finalize-local-pick`](design-chooser-finalize-local-pick.md) | darn | T12 |  |  | 34m<br>34m | gate, farm |

### Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **Autonomy levels with clear lym-level rules, and triage cadence per beam**<br>• Rename on/full so each says what it allows; one table in lym decides each level; triage immediate or batch per beam | [`autonomy-levels-rules`](design-autonomy-levels-rules.md)<br>[Sketch](decision-autonomy-levels-rules.md) |  | 38m<br>0m | orch, dobby, heddle, board, docs |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 22h<br>21h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>18h | shuttle |

### Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Real-GitHub test of the intake filter over a pinned lym-test issue** | [`intake-real-issue-filter`](design-intake-real-issue-filter.md) |  |  | 13h<br>13h | board |
| E4 |  | **Move dobbyengine intake cases onto dobbyengine.Run** | [`intake-cases-through-run`](design-intake-cases-through-run.md) |  |  | 13h<br>13h | dobby |
