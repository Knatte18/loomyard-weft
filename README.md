# Board

Rendered 2026-12-07 07:17 UTC; every age below is as of then.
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

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Glyph chain test for Python plans in planglyph**<br>• One broad TestGlyphChain_Python like the CSharp one; waits for the pyt trial report | [`python-glyph-chain-test`](design-python-glyph-chain-test.md) |  | 12h<br>12h | quarry, parsers |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (2)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds** | [`autonomy-executors`](design-autonomy-executors.md)<br>[Sketch](decision-autonomy-executors.md) | darn · light | Darn-Write | neve | `B [2]` | 15h<br>15h | dobby, arbiter, docs, stencil, orch |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer, level drops per item, and one orch prompt at every level** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · solid | T5 |  |  | 15h<br>14h | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (2)

[`test-speed`](design-test-speed.md) · Age 17h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fast tests for the farm integration tests of internal/gatecli**<br>• The farm integration tests dominate gatecli test time; share rigs, move decisions to farmcore, measure | [`ts-gatecli-farm`](design-ts-gatecli-farm.md) | darn · solid | landing · Finalize | neve | `B [2]` | 11h<br>11h | gate, farm, testkit |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Measure the test-speed gains again, before and after side by side**<br>• Paired before/after gate calls per P3 package with load recorded, to decide follow-ups | [`ts-remeasure`](design-ts-remeasure.md) | darn · research | T1 |  |  | 15h<br>11h | gate, testkit |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 15h<br>15h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 19h<br>19h | codex, claude |
| R3 |  | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) |  | 15h<br>15h | reed, process |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A .NET test run on a test farm crashes the CLR now and then**<br>• Internal CLR error 0x80131506, exit 134, on a warm second farm run of the C# fixture | [`farm-dotnet-clr-crash`](design-farm-dotnet-clr-crash.md) |  | 11h<br>11h | farm, dotnet |

### Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 19h<br>15h | gate, farm, quarry |
