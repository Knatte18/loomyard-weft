# Board

Rendered 2026-12-06 14:30 UTC; every age below is as of then.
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
| T5 | **Python on the farm: the uv-python toolchain, uv.lock wheel sends, and docs/python-hub.md** | [`python-farm`](design-python-farm.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1d<br>2h | farm, gate, docs |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (1)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Full autonomy as a dobby-driven module that acts, spawns cold agents or mails the orch** | [`autonomy-module`](design-autonomy-module.md)<br>[Sketch](decision-autonomy-module.md) | raddle |  | 7 |  | 44m<br>0m | dobby, orch, arbiter, creel |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (11)

[`test-speed`](design-test-speed.md) · Age 24m · Owner `neve`

### Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Fast tests for internal/loomcli** | [`ts-loomcli`](design-ts-loomcli.md) | darn · solid | Darn-Write | neve | `B [2]` | 23m<br>23m | loom |
| T9 | **Fast tests for internal/fabriccli** | [`ts-fabriccli`](design-ts-fabriccli.md) | darn · solid | Darn-Write | neve | `B [2]` | 23m<br>23m | fabric |
| T10 | **Fast tests for internal/battencli** | [`ts-battencli`](design-ts-battencli.md) | darn · solid | Darn-Write | neve | `B [2]` | 23m<br>23m | batten |
| T11 | **Fast tests for internal/beamcli** | [`ts-beamcli`](design-ts-beamcli.md) | darn · light | starting · Worktree-Create | neve |  | 23m<br>3m | dobby, cli |

### Ready (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Fast tests for internal/boardengine** | [`ts-boardengine`](design-ts-boardengine.md) | darn · light |  | 1 |  | 23m<br>3m | board |
| T13 | **Fast tests for internal/reedengine and internal/reedcli** | [`ts-reed`](design-ts-reed.md) | darn · solid |  | 2 |  | 23m<br>3m | reed |
| T14 | **Fast tests for internal/hubreconcile** | [`ts-hubreconcile`](design-ts-hubreconcile.md) | darn · light |  | 3 |  | 23m<br>3m | reconcile |
| T15 | **Fast tier0 tests for internal/configsync** | [`ts-configsync`](design-ts-configsync.md) | darn · light |  | 4 |  | 23m<br>3m | config |
| T16 | **Split the long single scenario tests of pairteardown and boardcli** | [`ts-scenario-splits`](design-ts-scenario-splits.md) | darn · light |  | 5 |  | 23m<br>3m | cleanup, board |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Cut the gate call's fixed cost: reuse the lym build on an unchanged tree, one git status, no repeated vet** | [`gate-call-fixed-cost`](design-gate-call-fixed-cost.md) | darn · solid | T5<br>T3 |  |  | 23m<br>3m | gate |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | T17 |  |  | 23m<br>3m | gate, farm |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **A hub daemon a narrowed area session starts runs in that session's narrow domain** | [`area-session-daemon-domain`](design-area-session-daemon-domain.md) | darn · solid | landing · Finalize | neve | `B [2]` | 17h<br>43m | creel, farm, process |

## [P0 Root: entries under no project](project-root.md) (10)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 5h<br>43m | claude, shuttle |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light |  | 6 |  | 24m<br>17m | farm, gate |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3h<br>3h | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>21h | farm |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 30m<br>28m | shuttle, orch |

### Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for account-reading-self-taken: Keep TestUsageEndpoint_Contract at tier3 and add one sentence to its doc comment saying it takes tier3 because it spends a real Claude login against an undocumented endpoint, so running it is the operator's call, like a desktop session.** | [`account-reading-ruling-bc55c7`](design-account-reading-ruling-bc55c7.md) |  | 22m<br>22m |  |
| E2 |  | **Decision for account-reading-self-taken: Choice (b): TestUsageEndpoint_Contract decodes each registered account's real credentials file and fails when claudeAiOauth.accessToken is not a non-empty string or claudeAiOauth.expiresAt is not a JSON number, skipping only when no account holds the file; loginWithToken's doc comment says its file takes the shape that test checks.** | [`account-reading-ruling-cb4403`](design-account-reading-ruling-cb4403.md) |  | 2m<br>2m |  |
| E3 |  | **Decision for python-gate-plans: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.** | [`python-gate-plan-ruling-cf51e3`](design-python-gate-plan-ruling-cf51e3.md) |  | 1h<br>1h |  |

### Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T5 |  | 2h<br>2h | gate, farm, quarry |
| F2 |  | **Tier1 farm test for a python hub: uv-managed CPython, a local wheel index and JUnit counts** | [`python-farm-roundtrip-test`](design-python-farm-roundtrip-test.md) | T5 |  | 41m<br>41m | farm, gate |
