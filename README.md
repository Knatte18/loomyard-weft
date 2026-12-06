# Board

Rendered 2026-12-06 15:47 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **7** | **A** | **auto** | `7` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (1)

[`python`](design-python.md) · Age 1d · Owner `neve`

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Python on the farm and in the gate, checked against real pytest output**<br>• Tier1 python farm round-trip test plus real pytest JUnit recordings for junitNamesTest | [`python-real-pytest`](design-python-real-pytest.md) | darn · solid | T17<br>T18 |  |  | 2h<br>26m | farm, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (5)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Autonomy module core: dispatch, run-post reroute, mail to the orch and reply relay** | [`autonomy-core`](design-autonomy-core.md)<br>[Sketch](decision-autonomy-core.md) | arras · solid | Plan-Write | neve | `B [2]` | 12m<br>12m | dobby, creel, orch, arbiter, burler, loom, webster, reed, docs, stencil |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Arbiter rulings stay on the run, never as board notes**<br>• A closed-scope ruling is recorded on the run; only its follow-up work reaches the board as a note in the task project | [`arbiter-rulings-off-board`](design-arbiter-rulings-off-board.md) | darn · solid | T4 |  |  | 1m<br>1m | arbiter, loom, shed, board |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds** | [`autonomy-executors`](design-autonomy-executors.md)<br>[Sketch](decision-autonomy-executors.md) | darn · light | T4<br>T1 |  |  | 12m<br>1m | dobby, arbiter, docs, stencil, orch |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer: a cold agent that answers a run's question at full, and level drops applied per item** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · light | T5 |  |  | 12m<br>12m | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **One orch prompt at every level: remove role-autonomy.md, docs, glossary and PATTERN** | [`autonomy-orch-prompt`](design-autonomy-orch-prompt.md)<br>[Sketch](decision-autonomy-orch-prompt.md) | darn · light | T6 |  |  | 12m<br>12m | orch, stencil, dobby, docs, heddle, pattern |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (5)

[`test-speed`](design-test-speed.md) · Age 1h · Owner `neve`

### Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fast tests for internal/loomcli** | [`ts-loomcli`](design-ts-loomcli.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | loom |
| T13 | **Fast tests for internal/reedengine and internal/reedcli** | [`ts-reed`](design-ts-reed.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | reed |
| T17 | **Cut the gate call's fixed cost: reuse the lym build on an unchanged tree, one git status, no repeated vet** | [`gate-call-fixed-cost`](design-gate-call-fixed-cost.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | gate |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | T17<br>T2 |  |  | 1h<br>26m | gate, farm |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure the test-speed gains again, before and after side by side**<br>• Paired before/after gate calls per P3 package with load recorded, to decide follow-ups | [`ts-remeasure`](design-ts-remeasure.md) | darn · research | T7<br>T8<br>T13<br>T17 |  |  | 24m<br>23m | gate, testkit |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T16 | **Split the long single scenario tests of pairteardown and boardcli** | [`ts-scenario-splits`](design-ts-scenario-splits.md) |  | 1h<br>1h | cleanup, board |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (0)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light | T17 |  |  | 1h<br>26m | farm, gate |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4h<br>4h | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 1h<br>1h | shuttle, orch |

### Enhancements (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for ts-loomcli: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result. The missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.** | [`ts-loomcli-ruling-aea04b`](design-ts-loomcli-ruling-aea04b.md) |  | 25m<br>25m |  |
| E2 |  | **Decision for ts-hubreconcile: Accept the missed 5 s tier1 target and make no further speed cut in this task; the fixer runs `lym gate test --wait --no-carry --host local --tier <n> ./internal/hubreconcile -- -count=1 -v` twice for tier 0 and twice for tier 1 on the final commit, one at a time in the foreground, replaces the change description's After rows and the Slowest tier1 test row with those runs, and keeps the note that the 5 s target is not met and what its floor is.** | [`ts-hubreconcile-ruling-4da8d0`](design-ts-hubreconcile-ruling-4da8d0.md) |  | 21m<br>21m |  |
| E3 |  | **Decision for ts-reed: Accept internal/reedcli tier2 against the 15 s target as it stands, with no further test cuts. The fixer re-runs the board entry's granted two tier2 runs per package on the final commit (lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v, and the same for ./internal/reedengine, one at a time in the foreground), replaces the description's tier2 figures that predate the review round with them and their load averages, and states that the reedcli target was accepted on its light-load run because its times follow machine load.** | [`ts-reed-ruling-6fdacb`](design-ts-reed-ruling-6fdacb.md) |  | 17m<br>17m |  |
| E4 |  | **Decision for ts-loomcli: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result; the missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.** | [`ts-loomcli-ruling-b18aaa`](design-ts-loomcli-ruling-b18aaa.md) |  | 15m<br>15m |  |
| E5 |  | **Decision for ts-scenario-splits: Keep the three per-test hubs and tmux servers in internal/pairteardown's tier2 tests; "one shared rig" is read as one rig shared by each broad test's steps, and the parallelism serves the speed aim.** | [`ts-scenario-spli-ruling-06ae53`](design-ts-scenario-spli-ruling-06ae53.md) |  | 11m<br>11m |  |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 4h<br>27m | gate, farm, quarry |
