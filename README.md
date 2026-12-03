# Board

Rendered 2026-12-03 11:55 UTC; every age below is as of then.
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
| `A [1]` | 5h absent · 7d 33% used, resets Dec 9 13:00 UTC, read 0m ago, forecast 34% |
| `B [2]` | 5h 81% used, resets Dec 3 12:30 UTC, read 0m ago, forecast 93% · 7d 22% used, resets Dec 9 16:00 UTC, read 0m ago, forecast 31% |
| Fresh session's account | `A [1]`: admits the session; total 0.46: weekly_spend 0.46 × 1, window_room 0 × 1 |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 KDE windows: lym windows open on their desktop and tile predictably](project-kde-windows.md) (1)

`kde-windows` · Age 3h · Lane `fast` · Owner `neve`

Window placement on KDE Plasma: open straight on the target desktop, and a clear tiling rule

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **KDE windows open on their target desktop and fill its existing tiling**<br>• Set the desktop at windowAdded, and fill the per-desktop KWin tiling the operator sets instead of building grids | [`kwin-open-on-home-desktop`](design-kwin-open-on-home-desktop.md) | darn | landing · Finalize | neve | `A [1]` | 3h<br>1h | desktop, termwindow |

## [P3 Autonomy settles known run stops itself, so lym runs overnight and only severe halts reach the operator on Slack](project-self-healing-autonomy.md) (3)

[`self-healing-autonomy`](design-self-healing-autonomy.md) · Age 5d · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **One rolling event record per hub in Bolt, written by every board write and every replay loss** | [`hub-event-record`](design-hub-event-record.md)<br>[Sketch](decision-hub-event-record.md) | darn · solid | T28 |  |  | 18h<br>18h | fabric, board, batten, dobby, report, cwd, testkit, pattern |

### Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy** | [`hub-event-writers`](design-hub-event-writers.md)<br>[Sketch](decision-hub-event-writers.md) | darn · light | T8 |  |  | 18h<br>18h | config, reconcile, dobby, loom, tender, shed, creel, batten, orch, heddle |
| T11 | **lym report digest renders a span of the hub event record as a short summary grouped by entry** | [`hub-event-digest`](design-hub-event-digest.md)<br>[Sketch](decision-hub-event-digest.md) | darn · light | T8 |  |  | 18h<br>18h | report |

## [P4 Fabric split into a git-free core, a layout package and a thin git engine](project-fabric-core.md) (2)

[`fabric-core`](design-fabric-core.md) · Age 6d · Lane `fast` · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design** | [`fabric-engine-comment-cut`](design-fabric-engine-comment-cut.md)<br>[Sketch](decision-fabric-engine-comment-cut.md) | darn · light | Friction-Reflect | neve | `A [1]` | 1d<br>1h | fabric, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T29 | **Measure the engine redesign's before and after figures into docs/research/speed/fabric-engine-redesign-2026-12.md** | [`fabric-redesign-measure`](design-fabric-redesign-measure.md)<br>[Sketch](decision-fabric-redesign-measure.md) | darn · docs | T28 |  |  | 1d<br>1d | docs, fabric |

## [P5 Fixes: bug and enhancement notes bundled into darn tasks by package](project-fix-wave.md) (4)

[`fix-wave`](design-fix-wave.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Arbiter circling verbs are refused: no attempt holds the stop**<br>• 4 of 13 arbiter attempts in 40 landed runs had their verb refused and handed the escalation on | [`arbiter-verbs-refused-no-hold`](design-arbiter-verbs-refused-no-hold.md) | darn | Darn-Write | neve | `B [2]` | 1h<br>7m | arbiter, loom |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Batten Run-Shed fails while its inner run lives on** | [`batten-shed-spawn-false-fail`](design-batten-shed-spawn-false-fail.md) | darn |  | 1 |  | 28m<br>7m | batten, loom |
| T5 | **Account show prints a stale blocked-until time** | [`account-blocked-until-stale`](design-account-blocked-until-stale.md) | darn |  | 2 |  | 36m<br>7m | claude |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 3d<br>1d | fabric, batten, dobby |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 6d · Owner `neve`

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | `draft` **Stage 1 of the closed area: supervisor, Landlock ABI 9 ruleset and socket grants, attach client and the in-area engines, token and relay** | [`area-seccomp-core`](design-area-seccomp-core.md)<br>[Sketch](decision-area-seccomp-core.md) | tapestry · solid |  |  |  | 6d<br>1d | reed, shuttle, claude, codex, creel, dobby, slack, process, cwd, git, cli, docs, pattern, batten |
| T16 | `draft` **Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside** | [`area-host-exits`](design-area-host-exits.md)<br>[Sketch](decision-area-host-exits.md) | darn · solid | T14 |  |  | 6d<br>1d | termwindow, hibernate, batten, ide, deploy, reed, claude, shuttle |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E17 |  | **machinecost: measure the cost of a Landlock ruleset per process start and file access** | [`machinecost-landlock-cost`](design-machinecost-landlock-cost.md) |  | 1d<br>1d | tools |

## [P8 Gate tier runs on a farm: Septim's WSL2 takes gate slots through a farm server](project-gate-farm.md) (2)

[`gate-farm`](design-gate-farm.md) · Age 3d · Lane `fast` · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Farm language seam: Go and .NET as implementations, shaped for Python later**<br>• The farm gains one seam per language for toolchain, caches, packages and run environment; .NET with NuGet first beside Go | [`farm-language-seam`](design-farm-language-seam.md) | darn | Darn-Write | neve | `B [2]` | 1d<br>3h | farm, dotnet |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Farm keeps a warm .NET working tree per hub** | [`farm-dotnet-warm-tree`](design-farm-dotnet-warm-tree.md) | T13 |  | 46m<br>46m | farm, dotnet |

## [P0 Root: entries under no project](project-root.md) (12)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Cap production file length with a ratchet and split the longest files**<br>• 41 production files pass 1000 lines; a pattern check stops growth and the longest are split | [`production-file-size-cap`](design-production-file-size-cap.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>1h | pattern |
| T17 | **Study: what review rounds and gates caught before landing, and the bugs that escaped** | [`review-catch-count`](design-review-catch-count.md) | darn · docs | landing · Finalize | neve | `A [1]` | 1h<br>1h | burler, gate, docs |
| T18 | **Study: one-shot agent against LoomYard on three landed tasks** | [`one-shot-comparison`](design-one-shot-comparison.md) | darn · docs | Darn-Write | neve | `A [1]` | 1h<br>1h | docs |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Every research report opens with a metadata and outcome preamble** | [`research-report-preamble`](design-research-report-preamble.md) | darn · light | T17<br>T18 |  |  | 34m<br>29m | docs, darn, stencil, pattern, board |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 1h<br>1h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>2w | shuttle |

### Enhancements (5)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 4h<br>3h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 3h<br>3h | claude |
| E5 |  | **Under full autonomy the orch triages and releases bug fixes itself** | [`full-auto-orch-releases`](design-full-auto-orch-releases.md) |  |  | 7m<br>7m | orch, dobby, board |
| E6 |  | **Reed status line button that sets the autonomy level** | [`reed-autonomy-button`](design-reed-autonomy-button.md) |  |  | 7m<br>7m | reed, config |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 4h<br>4h | claude, shuttle |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T12 | **Timing report splits review out of the implementer phase**<br>• lym report timing counts review, description and waiting batches as implementer time | [`timing-report-implementer-split`](design-timing-report-implementer-split.md) |  | 2h<br>1h | report |
