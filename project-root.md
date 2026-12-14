# P0 Root: entries under no project

Rendered 2026-12-14 11:48 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **fabric pull spins minutes in process after the Bolt rev-list, holding the board lock** | [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 2h<br>2h | fabric, git, board |
| T6 | **Count a bare git tag list as list-only in Burler** | [`burler-git-tag-list-mutating`](design-burler-git-tag-list-mutating.md) | darn · light | landing · Finalize | neve | `A [1]` | 18m<br>18m | burler |
| T8 | **Help a new machine install what lym and its hubs need**<br>• Find and install missing prerequisites | [`machine-setup-helper`](design-machine-setup-helper.md) | motif · light | Discussion-Burler-Fix | neve | `B [2]` | 43m<br>42m | cli, tools |
| T10 | **Deploy each lym build from Neve to every linked machine**<br>• Two machines with different lym builds swap the farm binary back and forth | [`farm-two-machine-builds`](design-farm-two-machine-builds.md) | motif · light | Discussion-Write | neve | `B [2]` | 29m<br>16m | farm, gate |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Fork git audit halts a run over a probe in a throwaway repository under .scratch** | [`fork-audit-git-dir-probe`](design-fork-audit-git-dir-probe.md) | darn · light | T6 |  |  | 2m<br>1m | burler |
| T4 | **Triage an intake pass notes together once the pass ends**<br>• Intake notes wait for the pass to end, then go to triage as one line at once | [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md) | darn · light | T1 |  |  | 58m<br>51m | board, dobby |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Show every hub on the machine in one view**<br>• Runs, halts and operator waits across the machine hubs | [`all-hubs-view`](design-all-hubs-view.md) | motif · light | T1<br>T4 |  |  | 43m<br>43m | board, orch |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Let the dobby file a recurring task each period**<br>• Support only, no recurring task filed | [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md) | darn · light | T1<br>T4<br>T5 |  |  | 43m<br>42m | dobby, board |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Show local and remote gate runs in the HTML view**<br>• Gate tier runs in flight and just ended, wherever started | [`gate-runs-view`](design-gate-runs-view.md) | motif · light | T1<br>T4<br>T5<br>T9<br>T10 |  |  | 29m<br>28m | gate, farm, board |

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Card, targeted and farm gates pass while tests that judge the change never run** | [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md) | darn · solid |  |  |  | 1m<br>0m | gate, webster, farm |
| T13 | `draft` **Farm tier1 gate kills the cmd/lym test binary at the memory limit** | [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md) | darn · light |  |  |  | 1m<br>0m | farm, gate, dotnet |
| T14 | `draft` **Dependency-Await halts failed when a held board lock defers a push** | [`dependency-await-board-lock`](design-dependency-await-board-lock.md) | darn · light |  |  |  | 1m<br>0m | loom, board |
| T15 | `draft` **Prescribed research follow-up slug exceeds the board's 32-character limit** | [`followup-slug-over-limit`](design-followup-slug-over-limit.md) | darn · light |  |  |  | 1m<br>0m | darn, stencil, board |
| T16 | `draft` **Entry scoping accepts a whole-tree tier2 call that the gate refuses a run agent** | [`scoping-whole-tree-tier2`](design-scoping-whole-tree-tier2.md) | darn · light |  |  |  | 1m<br>0m | board, gate, darn |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Copy and approve the host-git tenter policy for this hub** | [`hostgit-policy-approve`](design-hostgit-policy-approve.md) |  | 3h<br>3h | fabric |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 8d<br>6d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B6 |  | **Review round asks for a build that a later decision ruling rejected** | [`review-misses-later-ruling`](design-review-misses-later-ruling.md) |  | 1m<br>1m | burler, loom |

## Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Show the farm state and its throttle toggle in the hub view** | [`hub-view-farm-state`](design-hub-view-farm-state.md) |  |  | 15h<br>15h | board, farm |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 20h<br>19h | shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 2h<br>17m | farm, creel |
