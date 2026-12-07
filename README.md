# Board

Rendered 2026-12-07 11:27 UTC; every age below is as of then.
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

[`python`](design-python.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Implementer prompt tells the agent to rename Python symbols with rope, but nothing provides rope or says how to run it** | [`python-rename-tool-runnable`](design-python-rename-tool-runnable.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | webster, stencil, profiles |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Trial a Python hub gate run on the septim farm**<br>• **Parked**: Operator hold (2026-12-07): waits until the septim farm is on<br>• One darn run on pyt with its gate calls on the real septim farm | [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md) | darn · research | T4 |  |  | 1h<br>54m | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Set the Python hub's rename tool rule and rename check** | [`python-rename-to-followup-f1b2d0`](design-python-rename-to-followup-f1b2d0.md) |  | 16m<br>16m | config, profiles |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (4)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer, level drops per item, and one orch prompt at every level** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · solid | landing · Finalize | neve | `B [2]` | 19h<br>18h | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **The autonomy module offers draft releases to the orch instead of releasing them** | [`autonomy-draft-release-orch`](design-autonomy-draft-release-orch.md) | darn · solid |  | 3 |  | 3m<br>3m | dobby, orch, stencil |
| T13 | **Board config names the bundled-fixes project in a structured key** | [`bundled-fixes-project-key`](design-bundled-fixes-project-key.md) | darn · light |  | 1 |  | 1h<br>1h | dobby |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) |  | 1m<br>1m | dobby, creel |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (0)

[`test-speed`](design-test-speed.md) · Age 21h · Owner `neve`

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Survey every denial and outside need of a hub in a closed area**<br>• Walk the whole lyt trial in an area with tmux-tier tests and log what lym needs outside it<br>• `darn: writer fable[high]` | [`area-outside-needs-survey`](design-area-outside-needs-survey.md) | darn · research | Darn-Write | neve | `B [2]` | 2h<br>2h | shed |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A shell in the closed area reads the host bashrc and is denied**<br>• **Parked**: Operator hold (2026-12-07): waits for the T10 survey report and a design round<br>• Area panes print bashrc permission denied; give area shells their own rc | [`area-shell-bashrc`](design-area-shell-bashrc.md) | darn · light | T10<br>T6 |  |  | 2h<br>54m | reed, process |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Claude in the closed area starts in print mode, so login fails**<br>• **Parked**: Operator hold (2026-12-07): waits for the T10 survey report and a design round<br>• lym claude login inside the area: Claude reads stdin as no terminal | [`area-claude-login-print`](design-area-claude-login-print.md) | darn · solid | T2<br>T6 |  |  | 2h<br>54m | claude, process, reed |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T9<br>T2 |  | 19h<br>2h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (6)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Overrun chase sends a piecer while the run waits on a live gate** | [`overrun-chase-live-gate`](design-overrun-chase-live-gate.md) | darn · light | Darn-Write | neve | `B [2]` | 1h<br>1h | dobby |
| T12 | **A diverged branch pushes to a rescue branch instead of stopping sync** | [`sync-never-stops`](design-sync-never-stops.md) | darn · solid | Darn-Write | neve | `B [2]` | 1h<br>1h | fabric, tender |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md)<br>[Sketch](decision-typescript-support.md) | raddle |  | 2 |  | 23h<br>11m | gate, farm, quarry |
| T11 | **Ship a trial profile: a Sonnet writer drives real-hub tests, Fable analyses after** | [`trial-profile-sonnet-driver`](design-trial-profile-sonnet-driver.md) | darn · solid |  | 4 |  | 0m<br>0m | profiles, darn, heddle |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): Codex is disabled | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | darn · light | T6<br>T9 |  |  | 1d<br>54m | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 3h<br>3h | farm, gate |
