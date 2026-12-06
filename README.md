# Board

Rendered 2026-12-06 17:16 UTC; every age below is as of then.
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
| T2 | **Python on the farm and in the gate, checked against real pytest output**<br>• Tier1 python farm round-trip test plus real pytest JUnit recordings for junitNamesTest | [`python-real-pytest`](design-python-real-pytest.md) | darn · solid | Friction-Reflect | neve | `B [2]` | 4h<br>1h | farm, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (4)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Autonomy module core: dispatch, run-post reroute, mail to the orch and reply relay** | [`autonomy-core`](design-autonomy-core.md)<br>[Sketch](decision-autonomy-core.md) | arras · solid | Weave · Weaver | neve | `B [2]` | 1h<br>1h | dobby, creel, orch, arbiter, burler, loom, webster, reed, docs, stencil |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Arbiter rulings stay on the run, never as board notes**<br>• A closed-scope ruling is recorded on the run; only its follow-up work reaches the board as a note in the task project | [`arbiter-rulings-off-board`](design-arbiter-rulings-off-board.md) | darn · solid | T4 |  |  | 1h<br>1h | arbiter, loom, shed, board |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds** | [`autonomy-executors`](design-autonomy-executors.md)<br>[Sketch](decision-autonomy-executors.md) | darn · light | T4<br>T1 |  |  | 1h<br>1h | dobby, arbiter, docs, stencil, orch |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer, level drops per item, and one orch prompt at every level** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · solid | T5 |  |  | 1h<br>26m | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (2)

[`test-speed`](design-test-speed.md) · Age 3h · Owner `neve`

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Fast tests for internal/gatecli** | [`ts-gatecli`](design-ts-gatecli.md) | darn · solid | T2 |  |  | 3h<br>1h | gate, farm |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure the test-speed gains again, before and after side by side**<br>• Paired before/after gate calls per P3 package with load recorded, to decide follow-ups | [`ts-remeasure`](design-ts-remeasure.md) | darn · research | T7 |  |  | 1h<br>1h | gate, testkit |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Inside an area, read no Claude usage records of other hubs** | [`area-usage-other-hubs`](design-area-usage-other-hubs.md) | darn · light | landing · Finalize | neve | `B [2]` | 11m<br>11m | shuttle, claude |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 1h<br>1h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (6)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Entry measuring the gate's own cost cannot take its after figures in-run** | [`gate-cost-post-landing-measure`](design-gate-cost-post-landing-measure.md) | darn · light | landing · Finalize | neve | `B [2]` | 10m<br>10m | gate, stencil |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5h<br>5h | codex, claude |
| R3 |  | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) |  | 1h<br>1h | reed, process |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for python-real-pytest: Accept the gap — the farm round-trip test lands unrun in its committed form, inside the orch's 4-run cap, with the summary's Verification section saying so; no fixer work.** | [`python-real-pyte-ruling-cfc173`](design-python-real-pyte-ruling-cfc173.md) |  | 12m<br>12m |  |
| E2 |  | **Decision for python-real-pytest: Accept the farm round-trip test as landed (option b). It passed in run 20261206T165349Z, and later commits change only its uv-error skip/fatal branch and its no-record guard. The change description should state that passing run and that the test skips without uv on PATH.** | [`python-real-pyte-ruling-fcd189`](design-python-real-pyte-ruling-fcd189.md) |  | 3m<br>3m |  |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 5h<br>1h | gate, farm, quarry |
