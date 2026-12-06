# Board

Rendered 2026-12-06 15:04 UTC; every age below is as of then.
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

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Python on the farm: the uv-python toolchain, uv.lock wheel sends, and docs/python-hub.md** | [`python-farm`](design-python-farm.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1d<br>3h | farm, gate, docs |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (1)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Full autonomy as a dobby-driven module that acts, spawns cold agents or mails the orch** | [`autonomy-module`](design-autonomy-module.md)<br>[Sketch](decision-autonomy-module.md) | raddle |  | 3 |  | 1h<br>34m | dobby, orch, arbiter, creel |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (9)

[`test-speed`](design-test-speed.md) · Age 58m · Owner `neve`

### Running (6)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fast tests for internal/loomcli** | [`ts-loomcli`](design-ts-loomcli.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 58m<br>58m | loom |
| T10 | **Fast tests for internal/battencli** | [`ts-battencli`](design-ts-battencli.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 58m<br>58m | batten |
| T12 | **Fast tests for internal/boardengine** | [`ts-boardengine`](design-ts-boardengine.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 58m<br>37m | board |
| T13 | **Fast tests for internal/reedengine and internal/reedcli** | [`ts-reed`](design-ts-reed.md) | darn · solid | Darn-Write | neve | `B [2]` | 58m<br>37m | reed |
| T14 | **Fast tests for internal/hubreconcile** | [`ts-hubreconcile`](design-ts-hubreconcile.md) | darn · light | Darn-Write | neve | `B [2]` | 58m<br>37m | reconcile |
| T15 | **Fast tier0 tests for internal/configsync** | [`ts-configsync`](design-ts-configsync.md) | darn · light | starting · Worktree-Create | neve |  | 58m<br>37m | config |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Split the long single scenario tests of pairteardown and boardcli** | [`ts-scenario-splits`](design-ts-scenario-splits.md) | darn · light |  | 1 |  | 58m<br>37m | cleanup, board |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Cut the gate call's fixed cost: reuse the lym build on an unchanged tree, one git status, no repeated vet** | [`gate-call-fixed-cost`](design-gate-call-fixed-cost.md) | darn · solid | T5 |  |  | 58m<br>37m | gate |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | T17 |  |  | 58m<br>37m | gate, farm |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T11 | **Fast tests for internal/beamcli** | [`ts-beamcli`](design-ts-beamcli.md) |  | 58m<br>37m | dobby, cli |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (0)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light |  | 2 |  | 58m<br>52m | farm, gate |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3h<br>3h | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>21h | farm |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 1h<br>1h | shuttle, orch |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for ts-beamcli: In scope. The board entry's first How point asks for it, so the fixer builds it. The fixer names each decision the remaining tier1 tests drive that no tier0 row covers. Each one either moves into an I/O-free function in internal/beamcli, with rows in that package's tier0 table test, or the summary names why it needs a live rig. The summary's "tier0 layer was left as it is" bullet is replaced to match.** | [`ts-beamcli-ruling-8ce21e`](design-ts-beamcli-ruling-8ce21e.md) |  | 12m<br>12m |  |
| E2 |  | **Decision for ts-battencli: In scope: the fixer splits HubSlots' leave-out rules (dobbyreads.go:170-203) into a pure function over the facts already read about each run (entry, state, lock, owner, parked judgment), pins them as tier0 table rows, and moves to tier0 any other hub-backed row whose assertions such a function carries. It runs no measurement call beyond the record's spent grants. The change description keeps its measured figures and states plainly that the 10 s tier1 target is not met.** | [`ts-battencli-ruling-294d31`](design-ts-battencli-ruling-294d31.md) |  | 3m<br>3m |  |
| E3 |  | **Decision for python-gate-plans: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.** | [`python-gate-plan-ruling-cf51e3`](design-python-gate-plan-ruling-cf51e3.md) |  | 1h<br>1h |  |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T5 |  | 3h<br>3h | gate, farm, quarry |
| F2 |  | **Tier1 farm test for a python hub: uv-managed CPython, a local wheel index and JUnit counts** | [`python-farm-roundtrip-test`](design-python-farm-roundtrip-test.md) | T5 |  | 1h<br>1h | farm, gate |
