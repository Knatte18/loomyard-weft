# P0 Root: entries under no project

Rendered 2026-12-14 12:10 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **fabric pull spins minutes in process after the Bolt rev-list, holding the board lock** | [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 3h<br>2h | fabric, git, board |
| T10 | **Deploy each lym build from Neve to every linked machine**<br>• Two machines with different lym builds swap the farm binary back and forth | [`farm-two-machine-builds`](design-farm-two-machine-builds.md) | motif · light | Discussion-Burler-Review | neve | `A [1]` | 51m<br>38m | farm, gate |
| T18 | **Add lym machine setup reporting what this machine lacks for lym and its hubs** | [`machine-setup-report`](design-machine-setup-report.md)<br>[Sketch](decision-machine-setup-report.md) | darn · light | Darn-Write | neve | `A [1]` | 3m<br>3m | cli, gate, git, pattern |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Triage an intake pass notes together once the pass ends**<br>• Intake notes wait for the pass to end, then go to triage as one line at once | [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md) | darn · light | T1 |  |  | 1h<br>1h | board, dobby |
| T19 | **Let lym machine setup install what is missing after a yes at a terminal** | [`machine-setup-install`](design-machine-setup-install.md)<br>[Sketch](decision-machine-setup-install.md) | darn · light | T18 |  |  | 3m<br>3m | cli, docs |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Show every hub on the machine in one view**<br>• Runs, halts and operator waits across the machine hubs | [`all-hubs-view`](design-all-hubs-view.md) | motif · light | T1<br>T4 |  |  | 1h<br>1h | board, orch |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Let the dobby file a recurring task each period**<br>• Support only, no recurring task filed | [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md) | darn · light | T1<br>T4<br>T5 |  |  | 1h<br>1h | dobby, board |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Show local and remote gate runs in the HTML view**<br>• Gate tier runs in flight and just ended, wherever started | [`gate-runs-view`](design-gate-runs-view.md) | motif · light | T1<br>T4<br>T5<br>T9<br>T10 |  |  | 51m<br>50m | gate, farm, board |

## Layer E (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Card, targeted and farm gates pass while tests that judge the change never run** | [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md) | darn · solid | T10<br>T11 |  |  | 23m<br>21m | gate, webster, farm |
| T14 | **Dependency-Await halts failed when a held board lock defers a push** | [`dependency-await-board-lock`](design-dependency-await-board-lock.md) | darn · light | T1<br>T4<br>T5<br>T9<br>T11 |  |  | 24m<br>21m | loom, board |

## Layer F (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Farm tier1 gate kills the cmd/lym test binary at the memory limit** | [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md) | darn · light | T10<br>T11<br>T12 |  |  | 23m<br>21m | farm, gate, dotnet |
| T15 | **Prescribed research follow-up slug exceeds the board's 32-character limit** | [`followup-slug-over-limit`](design-followup-slug-over-limit.md) | darn · light | T1<br>T4<br>T5<br>T9<br>T11<br>T14 |  |  | 23m<br>21m | darn, stencil, board |
| T17 | **Review round asks for a build that a later decision ruling rejected** | [`review-misses-later-ruling`](design-review-misses-later-ruling.md) | darn · light | T14 |  |  | 23m<br>20m | burler, loom |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Entry scoping accepts a whole-tree tier2 call that the gate refuses a run agent** | [`scoping-whole-tree-tier2`](design-scoping-whole-tree-tier2.md) | darn · light | T1<br>T4<br>T5<br>T9<br>T10<br>T11<br>T14<br>T12<br>T13<br>T15 |  |  | 23m<br>21m | board, gate, darn |

## Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Run Rust gates on the farm** | [`farm-rust-support`](design-farm-rust-support.md) | darn · light | T10<br>T11<br>T13<br>T16<br>T12 |  |  | 8m<br>6m | farm, gate |

## Layer I (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Narrow Rust gate scope by cargo metadata** | [`rust-gate-scope-narrowing`](design-rust-gate-scope-narrowing.md) | darn · light | T10<br>T11<br>T13<br>T16<br>T12<br>T6 |  |  | 8m<br>6m | gate, quarry |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Copy and approve the host-git tenter policy for this hub** | [`hostgit-policy-approve`](design-hostgit-policy-approve.md) |  | 3h<br>9m | fabric |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 8d<br>6d | codex, claude |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Show the farm state and its throttle toggle in the hub view** | [`hub-view-farm-state`](design-hub-view-farm-state.md) |  |  | 16h<br>9m | board, farm |
| E3 |  | **Scope Rust gate runs by plan glyphs** | [`rust-gate-plan-glyphs`](design-rust-gate-plan-glyphs.md) | `qry:T5` |  | 6m<br>6m | gate, quarry |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 21h<br>19h | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 2h<br>39m | farm, creel |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **Fork git audit halts a run over a probe in a throwaway repository under .scratch** | [`fork-audit-git-dir-probe`](design-fork-audit-git-dir-probe.md) |  | 24m<br>23m | burler |
