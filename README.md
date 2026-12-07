# Board

Rendered 2026-12-07 12:18 UTC; every age below is as of then.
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

### Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Trial a Python hub gate run on the septim farm**<br>• **Parked**: Operator hold (2026-12-07): waits until the septim farm is on<br>• One darn run on pyt with its gate calls on the real septim farm | [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md) | darn · research | T17 |  |  | 2h<br>8m | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Set the Python hub's rename tool rule and rename check** | [`python-rename-to-followup-f1b2d0`](design-python-rename-to-followup-f1b2d0.md) |  | 1h<br>1h | config, profiles |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (8)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **The autonomy module offers draft releases to the orch instead of releasing them** | [`autonomy-draft-release-orch`](design-autonomy-draft-release-orch.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 55m<br>55m | dobby, orch, stencil |

### Enhancements (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) |  | 52m<br>52m | dobby, creel |
| E4 |  | **Dead code: stopclass rowNames.name has no caller from a main** | [`dead-stopclass-rownames-name`](design-dead-stopclass-rownames-name.md) |  | 0m<br>0m | orch |
| E5 |  | **Dead code: stopclass rowNames.text has no caller from a main** | [`dead-stopclass-rownames-text`](design-dead-stopclass-rownames-text.md) |  | 0m<br>0m | orch |
| E6 |  | **Dead code: stopclass rowNames.cell has no caller from a main** | [`dead-stopclass-rownames-cell`](design-dead-stopclass-rownames-cell.md) |  | 0m<br>0m | orch |
| E7 |  | **Dead code: driftengine.JudgeAskParentKeyName has no caller from a main** | [`dead-drift-judge-ask-keyname`](design-dead-drift-judge-ask-keyname.md) |  | 0m<br>0m | drift |
| E8 |  | **Dead code: loomengine.DiscussionInteractiveKeyName has no caller from a main** | [`dead-loom-discussion-keyname`](design-dead-loom-discussion-keyname.md) |  | 0m<br>0m | loom |
| E9 |  | **Dead code: loomengine.RaddleAutoApproveKeyName has no caller from a main** | [`dead-loom-raddle-approve-keyname`](design-dead-loom-raddle-approve-keyname.md) |  | 0m<br>0m | loom |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (0)

[`test-speed`](design-test-speed.md) · Age 22h · Owner `neve`

## [P4 TypeScript support in lym through the language table](project-typescript.md) (7)

[`typescript`](design-typescript.md) · Age 8m · Owner `neve`

### Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **The test counter becomes a declared concern, with the vitest counter, and farm dependency dirs belong to their kind** | [`counter-kind-registry`](design-counter-kind-registry.md)<br>[Sketch](decision-counter-kind-registry.md) | darn · light |  | 2 |  | 8m<br>8m | gate, farm, cwd |
| T6 | **No named glyph alphabet outside the alphabet registry and the plan kinds, and a TypeScript lens set** | [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md)<br>[Sketch](decision-glyph-alphabet-neutral.md) | darn · light |  | 3 |  | 8m<br>8m | parsers, webster, quarry, lenses, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The import closure is shared in importimpact, and the node-dist toolchain kind** | [`import-closure-node-dist`](design-import-closure-node-dist.md)<br>[Sketch](decision-import-closure-node-dist.md) | darn · light | T1<br>T6 |  |  | 8m<br>8m | gate, farm, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Language-neutral card seeds, the typescript-test-files scope kind and the typescript row** | [`typescript-scope-row`](design-typescript-scope-row.md)<br>[Sketch](decision-typescript-scope-row.md) | darn · light | T13<br>T1<br>T6 |  |  | 8m<br>8m | gate, parsers |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | T14<br>T1<br>T6<br>T13 |  |  | 8m<br>8m | farm, gate, pattern |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15<br>T7<br>T11<br>T1<br>T13<br>T14 |  |  | 8m<br>8m | gate, loom, stencil, darn, docs |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T1<br>T6<br>T13<br>T14<br>T15 |  |  | 8m<br>8m | quarry, parsers, gate, docs |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 11d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Survey every denial and outside need of a hub in a closed area**<br>• Walk the whole lyt trial in an area with tmux-tier tests and log what lym needs outside it<br>• `darn: writer fable[high]` | [`area-outside-needs-survey`](design-area-outside-needs-survey.md) | darn · research | Darn-Write | neve | `B [2]` | 3h<br>3h | shed |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A shell in the closed area reads the host bashrc and is denied**<br>• **Parked**: Operator hold (2026-12-07): waits for the T10 survey report and a design round<br>• Area panes print bashrc permission denied; give area shells their own rc | [`area-shell-bashrc`](design-area-shell-bashrc.md) | darn · light | T10 |  |  | 3h<br>1h | reed, process |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Claude in the closed area starts in print mode, so login fails**<br>• **Parked**: Operator hold (2026-12-07): waits for the T10 survey report and a design round<br>• lym claude login inside the area: Claude reads stdin as no terminal | [`area-claude-login-print`](design-area-claude-login-print.md) | darn · solid | T2 |  |  | 3h<br>1h | claude, process, reed |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T9<br>T2 |  | 20h<br>3h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Ship a driver profile: research with a Sonnet writer** | [`trial-profile-sonnet-driver`](design-trial-profile-sonnet-driver.md) | darn · light | Code-Bouncer | neve | `B [2]` | 51m<br>49m | profiles, darn, heddle |
| T12 | **A diverged branch pushes to a rescue branch instead of stopping sync** | [`sync-never-stops`](design-sync-never-stops.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>2h | fabric, tender |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The board README leads a parked entry's title with a parked tag**<br>• Show parked as a code span before the title, as draft is shown | [`readme-parked-tag`](design-readme-parked-tag.md) | darn · speed |  | 1 |  | 8m<br>8m | board |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): Codex is disabled | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | darn · light | T9 |  |  | 1d<br>1h | codex, claude |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 4h<br>4h | farm, gate |
