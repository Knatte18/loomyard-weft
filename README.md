# Board

Rendered 2026-12-14 14:17 UTC; every age below is as of then.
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
| Re-login | `A [1]` 16d 5h left, until Dec 30 19:48 UTC; `B [2]` 13d 19h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P7 Bring tenter into lym: the agents lym spawns run confined by tenter](project-closed-area.md) (5)

[`closed-area`](design-closed-area.md) · Age 2w · Owner `neve`

tenter wraps each LLM session and gate tier behind the shuttle.tenting switch; next the sessions config dir in Bolt, restarts on a switch change, the network policy and the lyt trial.

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Carry a tented agent mail to its own hub orch, which runs unconfined** | [`tent-mail-to-own-orch`](design-tent-mail-to-own-orch.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 19m<br>19m | creel, shuttle |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial agents under tenter on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of agents under tenter on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T4 |  | 7d<br>19m | shed, creel, slack, farm |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | `parked` **Give a tented Codex session a chatgpt trusted route**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• chatgpt route, base URL on the command line, pinned token file under a placeholder lym fills | [`tented-codex-route`](design-tented-codex-route.md) |  | 3d<br>3d | codex, shuttle |

### Features (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Route a tented session's records and board git writes through the broker**<br>• Close Bolt's common dir objects, refs and logs grants, the gap the code store's read-only grants leave | [`tent-records-git-via-broker`](design-tent-records-git-via-broker.md) |  | 2h<br>2h |  |
| F2 |  | **Run untented with tenting n/a on a machine without Landlock, and switch tenting in Reed** | [`tenting-na-without-landlock`](design-tenting-na-without-landlock.md) |  | 18h<br>49m | shuttle, reed |

## [P0 Root: entries under no project](project-root.md) (23)

Owner `neve`

### Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Hub view frame: lym view server, trust boundary, hubs and layouts** | [`hub-view-frame`](design-hub-view-frame.md)<br>[Sketch](decision-hub-view-frame.md) | arras · solid | Weave · Weaver | neve | `B [2]` | 50m<br>50m | config, cwd, heddle, docs |
| T5 | **Sign a release at a production deploy and install a verified release on a receiving machine** | [`release-sign-install`](design-release-sign-install.md)<br>[Sketch](decision-release-sign-install.md) | arras · solid | Weave · Weaver | neve | `B [2]` | 1h<br>1h | deploy, farm, gate, cwd, cli, quarry |
| T6 | **Run Rust gates on the farm** | [`farm-rust-support`](design-farm-rust-support.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 2h<br>29m | farm, gate |
| T12 | **Card, targeted and farm gates pass while tests that judge the change never run** | [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 2h<br>29m | gate, webster, farm |
| T13 | **Farm tier1 gate kills the cmd/lym test binary at the memory limit** | [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md) | darn · light | landing · Finalize | neve | `B [2]` | 2h<br>29m | farm, gate, dotnet |
| T15 | **Prescribed research follow-up slug exceeds the board's 32-character limit** | [`followup-slug-over-limit`](design-followup-slug-over-limit.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>29m | darn, stencil, board |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Dependency-Await halts failed when a held board lock defers a push** | [`dependency-await-board-lock`](design-dependency-await-board-lock.md) | darn · light |  | 1 |  | 2h<br>1h | loom, board |

### Layer A (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Hub view Now panels: hub run counts, gate runs and the inbox read** | [`hub-view-now`](design-hub-view-now.md)<br>[Sketch](decision-hub-view-now.md) | darn · light | T2 |  |  | 50m<br>50m | gate, landing, config, docs |
| T16 | **Entry scoping accepts a whole-tree tier2 call that the gate refuses a run agent** | [`scoping-whole-tree-tier2`](design-scoping-whole-tree-tier2.md) | darn · light | T12 |  |  | 2h<br>29m | board, gate, darn |
| T17 | **Review round asks for a build that a later decision ruling rejected** | [`review-misses-later-ruling`](design-review-misses-later-ruling.md) | darn · light | T14 |  |  | 2h<br>2h | burler, loom |
| T19 | **Bring the cmd/lym tier1 test binary under the farm memory limit** | [`cmd-lym-tier1-memory`](design-cmd-lym-tier1-memory.md) | darn · light | T13 |  |  | 11m<br>11m | gate, farm |
| T20 | **Tented creel smoke tests time out under gate load** | [`creel-smoke-load-timeouts`](design-creel-smoke-load-timeouts.md) | darn · light | T4 |  |  | 7m<br>6m | creel, shuttle |

### Layer B (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Hub view actions: verbs as children, header, farm switches, inbox actions and dev mode** | [`hub-view-actions`](design-hub-view-actions.md)<br>[Sketch](decision-hub-view-actions.md) | arras · solid | T3 |  |  | 50m<br>50m | process, fabric, cwd, dobby, gate, farm, docs |
| T8 | **Narrow Rust gate scope by cargo metadata** | [`rust-gate-scope-narrowing`](design-rust-gate-scope-narrowing.md) | darn · light | T12<br>T16<br>T6 |  |  | 2h<br>29m | gate, quarry |
| T10 | **Let the farm pin a release key and swap its server only to a verified, newer release** | [`farm-release-swap`](design-farm-release-swap.md)<br>[Sketch](decision-farm-release-swap.md) | arras · solid | T5<br>U1<br>T12 |  |  | 1h<br>29m | farm, gate, docs, heddle, pattern |

### Layer C (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Scope Rust gate runs by plan glyphs** | [`rust-gate-plan-glyphs`](design-rust-gate-plan-glyphs.md) | darn | T8 |  |  | 2h<br>19m | gate, quarry |
| T11 | **Hub view Runs layout with the markdown renderer** | [`hub-view-runs`](design-hub-view-runs.md)<br>[Sketch](decision-hub-view-runs.md) | darn · light | T7 |  |  | 50m<br>50m | config, docs |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Hub view Board and Cost layouts, retiring the board server** | [`hub-view-board-cost`](design-hub-view-board-cost.md)<br>[Sketch](decision-hub-view-board-cost.md) | arras · solid | T11 |  |  | 50m<br>50m | board, report, process, config, docs, pattern |

### Operator steps (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Deploy by hand and trust Neve release key on each receiving machine** | [`release-trust-hand-steps`](design-release-trust-hand-steps.md) | T5 |  | 1h<br>1h | deploy, farm |
| U2 |  | **Copy and approve the host-git tenter policy for this hub** | [`hostgit-policy-approve`](design-hostgit-policy-approve.md) |  |  | 5h<br>2h | fabric |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 8d<br>6d | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E4 |  | **Grant loomyard tented agents its sandbox hubs** | [`loomyard-tenter-grants-lyt`](design-loomyard-tenter-grants-lyt.md) | R2 |  | 23h<br>22h | shuttle |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F4 |  | **Let approved lym machines trade work, the gate farm among it**<br>• Every machine lym runs on can serve as a peer farm for machines it has approved, within limits it sets | [`lym-peer-mesh`](design-lym-peer-mesh.md) |  | 4h<br>49m | farm, creel |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **Let the dobby file a recurring task each period**<br>• Support only, no recurring task filed | [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md) |  | 3h<br>1h | dobby, board |
