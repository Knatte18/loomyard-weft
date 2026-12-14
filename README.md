# Board

Rendered 2026-12-14 12:33 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | **immediate** | **bug,enhancement,research** | **off** | _next_ (machine) | **9** | **A** | **auto** | `9` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | **farm-first** |
| Intake | every `60` min, triage wait `1` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 16d 7h left, until Dec 30 19:48 UTC; `B [2]` 13d 21h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Drop the tent's code-store write grants and refuse a tent that can still write it** | [`tent-git-grants-drop`](design-tent-git-grants-drop.md)<br>[Sketch](decision-tent-git-grants-drop.md) | darn · light | Describe | neve | `A [1]` | 19h<br>16h | shuttle, pattern |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T7 |  | 7d<br>32m | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 2d<br>2d | codex, shuttle |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Route a tented session's records and board git writes through the broker**<br>• Close Bolt's common dir objects, refs and logs grants, the gap the code store's read-only grants leave | [`tent-records-git-via-broker`](design-tent-records-git-via-broker.md) | T7 |  | 57m<br>31m |  |
| F2 |  | **Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed** | [`tenting-na-without-landlock`](design-tenting-na-without-landlock.md) | T7 |  | 16h<br>16h | shuttle, reed |

## [P0 Root: entries under no project](project-root.md) (22)

Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **fabric pull spins minutes in process after the Bolt rev-list, holding the board lock** | [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md) | darn · solid | landing · Finalize | neve | `B [2]` | 3h<br>2h | fabric, git, board |
| T2 | **Build the interactive hub view the GUI spec draws**<br>• One live view from docs/design/gui/spec.md, holding every hub on the machine, gate runs and the farm state | [`hub-view`](design-hub-view.md) | motif | Discussion-Write | neve | `B [2]` | 16h<br>11m | board, orch, gate, farm |
| T18 | **Add lym machine setup reporting what this machine lacks for lym and its hubs** | [`machine-setup-report`](design-machine-setup-report.md)<br>[Sketch](decision-machine-setup-report.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 26m<br>26m | cli, gate, git, pattern |

### Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Triage an intake pass notes together once the pass ends**<br>• Intake notes wait for the pass to end, then go to triage as one line at once | [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md) | darn · light | T1 |  |  | 1h<br>1h | board, dobby |
| T5 | **Sign a release at a production deploy and install a verified release on a receiving machine** | [`release-sign-install`](design-release-sign-install.md)<br>[Sketch](decision-release-sign-install.md) | arras · solid | T18 |  |  | 0m<br>0m | deploy, farm, gate, cwd, cli, quarry |
| T19 | **Let lym machine setup install what is missing after a yes at a terminal** | [`machine-setup-install`](design-machine-setup-install.md)<br>[Sketch](decision-machine-setup-install.md) | darn · light | T18 |  |  | 26m<br>26m | cli, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Let the dobby file a recurring task each period**<br>• Support only, no recurring task filed | [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md) | darn · light | T1<br>T4 |  |  | 1h<br>11m | dobby, board |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Let the farm pin a release key and swap its server only to a verified, newer release** | [`farm-release-swap`](design-farm-release-swap.md)<br>[Sketch](decision-farm-release-swap.md) | arras · solid | T5<br>T7<br>U1 |  |  | 0m<br>0m | farm, gate, docs, heddle, pattern |
| T14 | **Dependency-Await halts failed when a held board lock defers a push** | [`dependency-await-board-lock`](design-dependency-await-board-lock.md) | darn · light | T1<br>T4<br>T9 |  |  | 46m<br>11m | loom, board |

### Layer D (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Card, targeted and farm gates pass while tests that judge the change never run** | [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md) | darn · solid | T10 |  |  | 46m<br>0m | gate, webster, farm |
| T15 | **Prescribed research follow-up slug exceeds the board's 32-character limit** | [`followup-slug-over-limit`](design-followup-slug-over-limit.md) | darn · light | T1<br>T4<br>T9<br>T14 |  |  | 46m<br>11m | darn, stencil, board |
| T17 | **Review round asks for a build that a later decision ruling rejected** | [`review-misses-later-ruling`](design-review-misses-later-ruling.md) | darn · light | T14 |  |  | 46m<br>43m | burler, loom |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Farm tier1 gate kills the cmd/lym test binary at the memory limit** | [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md) | darn · light | T10<br>T12 |  |  | 46m<br>0m | farm, gate, dotnet |

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Entry scoping accepts a whole-tree tier2 call that the gate refuses a run agent** | [`scoping-whole-tree-tier2`](design-scoping-whole-tree-tier2.md) | darn · light | T1<br>T4<br>T9<br>T10<br>T14<br>T12<br>T13<br>T15 |  |  | 46m<br>0m | board, gate, darn |

### Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Run Rust gates on the farm** | [`farm-rust-support`](design-farm-rust-support.md) | darn · light | T10<br>T13<br>T16<br>T12 |  |  | 30m<br>0m | farm, gate |

### Layer H (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Narrow Rust gate scope by cargo metadata** | [`rust-gate-scope-narrowing`](design-rust-gate-scope-narrowing.md) | darn · light | T10<br>T13<br>T16<br>T12<br>T6 |  |  | 30m<br>0m | gate, quarry |

### Operator steps (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Deploy by hand and trust Neve release key on each receiving machine** | [`release-trust-hand-steps`](design-release-trust-hand-steps.md) | T5 |  | 0m<br>0m | deploy, farm |
| U2 |  | **Copy and approve the host-git tenter policy for this hub** | [`hostgit-policy-approve`](design-hostgit-policy-approve.md) |  |  | 3h<br>32m | fabric |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 8d<br>6d | codex, claude |

### Enhancements (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Scope Rust gate runs by plan glyphs** | [`rust-gate-plan-glyphs`](design-rust-gate-plan-glyphs.md) | `qry:T5` |  | 29m<br>28m | gate, quarry |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 21h<br>20h | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 2h<br>1h | farm, creel |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **Deploy each lym build from Neve to every linked machine**<br>• Two machines with different lym builds swap the farm binary back and forth | [`farm-two-machine-builds`](design-farm-two-machine-builds.md)<br>[Sketch](decision-farm-two-machine-builds.md) |  | 1h<br>8m | farm, gate |
