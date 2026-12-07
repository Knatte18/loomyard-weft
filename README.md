# Board

Rendered 2026-12-07 08:25 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **4** | **A** | **auto** | `4` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | on |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (3)

[`python`](design-python.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Per-language behaviour in planglyph, no C#-else-Go branches**<br>• Replace planglyph C#-else-Go branches with per-language behaviour; fixes the three Python method faults | [`py-planglyph-methods`](design-py-planglyph-methods.md) | darn · solid | landing · Finalize | neve | `B [2]` | 36m<br>24m | parsers, quarry |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **RefScope reads a dotted Python module self glyph as a path**<br>• shapes.circle# scopes a file named shapes.circle, and a one-segment module scopes a directory | [`py-module-scope-as-path`](design-py-module-scope-as-path.md) | darn · light | T2 |  |  | 36m<br>29m | parsers |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R4 |  | **Tapestry trial on pyt to run the Python glyph chain on real code**<br>• One tapestry task on pyt that creates, re-signs and renames Python methods | [`pyt-tapestry-trial`](design-pyt-tapestry-trial.md) | T4 |  | 27m<br>27m | parsers, quarry |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (2)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds** | [`autonomy-executors`](design-autonomy-executors.md)<br>[Sketch](decision-autonomy-executors.md) | darn · light | Darn-Write | neve | `B [2]` | 16h<br>16h | dobby, arbiter, docs, stencil, orch |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer, level drops per item, and one orch prompt at every level** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · solid | T5 |  |  | 16h<br>15h | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (2)

[`test-speed`](design-test-speed.md) · Age 18h · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Cut internal/loomcli tier1 test time to its 15 s target**<br>• loomcli tier1 still 25-29 s after the test-speed cuts | [`loomcli-tier1-speed`](design-loomcli-tier1-speed.md) | darn · solid | Darn-Write | neve | `B [2]` | 9m<br>9m | loom, testkit |
| T3 | **Cut internal/gatecli tier1 and tier2 test time to their targets**<br>• gatecli still 34-51 s against 20 and 30 s targets; no remote farm | [`gatecli-speed-rest`](design-gatecli-speed-rest.md) | darn · solid | Darn-Write | neve | `B [2]` | 9m<br>9m | gate, farm, testkit |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 16h<br>16h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) | darn · research |  | 1 |  | 16h<br>0m | reed, process |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | `draft` **A .NET test run on a test farm crashes the CLR now and then**<br>• Internal CLR error 0x80131506, exit 134, on a warm second farm run of the C# fixture | [`farm-dotnet-clr-crash`](design-farm-dotnet-clr-crash.md) | darn · light | T3 |  |  | 12h<br>0m | farm, dotnet |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 21h<br>21h | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 43m<br>43m | farm, gate |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T2<br>T4<br>R4 |  | 20h<br>27m | gate, farm, quarry |
