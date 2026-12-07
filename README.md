# Board

Rendered 2026-12-07 10:25 UTC; every age below is as of then.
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

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (2)

[`python`](design-python.md) · Age 2d · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Implementer prompt tells the agent to rename Python symbols with rope, but nothing provides rope or says how to run it** | [`python-rename-tool-runnable`](design-python-rename-tool-runnable.md) | darn · light |  | 2 |  | 26m<br>14m | webster, stencil, profiles |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **Trial a Python hub gate run on the septim farm**<br>• One darn run on pyt with its gate calls on the real septim farm | [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md) | darn · research |  |  |  | 46m<br>46m | farm, gate |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (3)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Autonomy module executors: ruling-note prune, tidy removals, note bundling and release, held rounds** | [`autonomy-executors`](design-autonomy-executors.md)<br>[Sketch](decision-autonomy-executors.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 18h<br>18h | dobby, arbiter, docs, stencil, orch |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **The answerer, level drops per item, and one orch prompt at every level** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) | darn · solid | T5 |  |  | 18h<br>17h | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern |
| T13 | **Board config names the bundled-fixes project in a structured key** | [`bundled-fixes-project-key`](design-bundled-fixes-project-key.md) | darn · light | T5 |  |  | 6m<br>6m | dobby |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (1)

[`test-speed`](design-test-speed.md) · Age 20h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Re-measure internal/loomcli tier1 under load and cut what still misses** | [`loomcli-tier1-sp-followup-4f9a06`](design-loomcli-tier1-sp-followup-4f9a06.md) | darn · research | landing · Finalize | neve | `B [2]` | 1h<br>46m | loom, testkit |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 10d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Survey every denial and outside need of a hub in a closed area**<br>• Walk the whole lyt trial in an area with tmux-tier tests and log what lym needs outside it<br>• `darn: writer fable[high]` | [`area-outside-needs-survey`](design-area-outside-needs-survey.md) | darn · research | Darn-Write | neve | `B [2]` | 1h<br>1h | shed |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **A shell in the closed area reads the host bashrc and is denied**<br>• Area panes print bashrc permission denied; give area shells their own rc | [`area-shell-bashrc`](design-area-shell-bashrc.md) | darn · light | T10 |  |  | 1h<br>1h | reed, process |
| T9 | `draft` **Claude in the closed area starts in print mode, so login fails**<br>• lym claude login inside the area: Claude reads stdin as no terminal | [`area-claude-login-print`](design-area-claude-login-print.md) | darn · solid | T2 |  |  | 1h<br>1h | claude, process, reed |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T9<br>T2 |  | 18h<br>1h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (6)

Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Push a paused run and alarm the orch when a hub owes origin too long**<br>• A paused run kept committing with no push for hours, and nothing told the orch | [`paused-run-commits-unpushed`](design-paused-run-commits-unpushed.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 1h<br>1h | fabric, tender, dobby |

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Overrun chase sends a piecer while the run waits on a live gate** | [`overrun-chase-live-gate`](design-overrun-chase-live-gate.md) | darn · light |  | 3 |  | 13m<br>13m | dobby |
| T11 | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | motif |  | 1 |  | 22h<br>45m | gate, farm, quarry |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A diverged branch pushes to a rescue branch instead of stopping sync** | [`sync-never-stops`](design-sync-never-stops.md) | darn · solid | T4 |  |  | 15m<br>15m | fabric, tender |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 23h<br>23h | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 2h<br>2h | farm, gate |
