# Board

Rendered 2026-12-07 12:48 UTC; every age below is as of then.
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
| T3 | **Trial a Python hub gate run on the septim farm**<br>• **Parked**: Operator hold (2026-12-07): waits until the septim farm is on<br>• One darn run on pyt with its gate calls on the real septim farm | [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md) | darn · research | T17 |  |  | 3h<br>38m | farm, gate |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Set the Python hub's rename tool rule and rename check** | [`python-rename-to-followup-f1b2d0`](design-python-rename-to-followup-f1b2d0.md) |  | 1h<br>1h | config, profiles |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (2)

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Remove the six functions no main reaches since autonomy-answerer**<br>• Fix the reachability guard: dead stopclass, drift and loom key names | [`dead-code-after-answerer`](design-dead-code-after-answerer.md) | darn · speed |  | 2 |  | 30m<br>29m | orch, drift, loom |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) |  | 1h<br>1h | dobby, creel |

### Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T7 | **The autonomy module offers draft releases to the orch instead of releasing them** | [`autonomy-draft-release-orch`](design-autonomy-draft-release-orch.md) |  | 1h<br>1h | dobby, orch, stencil |

## [P3 Fast tests: a fabricengine-style rewrite of the slowest packages and a cheaper gate call](project-test-speed.md) (0)

[`test-speed`](design-test-speed.md) · Age 22h · Owner `neve`

## [P4 TypeScript support in lym through the language table](project-typescript.md) (7)

[`typescript`](design-typescript.md) · Age 38m · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **The test counter becomes a declared concern, with the vitest counter, and farm dependency dirs belong to their kind** | [`counter-kind-registry`](design-counter-kind-registry.md)<br>[Sketch](decision-counter-kind-registry.md) | darn · light | starting · Worktree-Create | neve |  | 38m<br>38m | gate, farm, cwd |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **No named glyph alphabet outside the alphabet registry and the plan kinds, and a TypeScript lens set** | [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md)<br>[Sketch](decision-glyph-alphabet-neutral.md) | darn · light |  | 1 |  | 38m<br>38m | parsers, webster, quarry, lenses, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The import closure is shared in importimpact, and the node-dist toolchain kind** | [`import-closure-node-dist`](design-import-closure-node-dist.md)<br>[Sketch](decision-import-closure-node-dist.md) | darn · light | T1<br>T6 |  |  | 38m<br>38m | gate, farm, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Language-neutral card seeds, the typescript-test-files scope kind and the typescript row** | [`typescript-scope-row`](design-typescript-scope-row.md)<br>[Sketch](decision-typescript-scope-row.md) | darn · light | T13<br>T1<br>T6 |  |  | 38m<br>38m | gate, parsers |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | T14<br>T1<br>T6<br>T13 |  |  | 38m<br>38m | farm, gate, pattern |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15<br>T11<br>T1<br>T13<br>T14 |  |  | 38m<br>38m | gate, loom, stencil, darn, docs |

### Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T1<br>T6<br>T13<br>T14<br>T15 |  |  | 38m<br>38m | quarry, parsers, gate, docs |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (4)

[`closed-area`](design-closed-area.md) · Age 11d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Survey every denial and outside need of a hub in a closed area**<br>• Walk the whole lyt trial in an area with tmux-tier tests and log what lym needs outside it<br>• `darn: writer fable[high]` | [`area-outside-needs-survey`](design-area-outside-needs-survey.md) | darn · research | landing · Finalize | neve | `B [2]` | 4h<br>4h | shed |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **A shell in the closed area reads the host bashrc and is denied**<br>• **Parked**: Operator hold (2026-12-07): waits for the T10 survey report and a design round<br>• Area panes print bashrc permission denied; give area shells their own rc | [`area-shell-bashrc`](design-area-shell-bashrc.md) | darn · light | T10 |  |  | 4h<br>2h | reed, process |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Claude in the closed area starts in print mode, so login fails**<br>• **Parked**: Operator hold (2026-12-07): waits for the T10 survey report and a design round<br>• lym claude login inside the area: Claude reads stdin as no terminal | [`area-claude-login-print`](design-area-claude-login-print.md) | darn · solid | T2 |  |  | 4h<br>2h | claude, process, reed |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial the closed area on the sandbox hub lyt before any real hub**<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T9<br>T2 |  | 20h<br>4h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Ship a driver profile: research with a Sonnet writer** | [`trial-profile-sonnet-driver`](design-trial-profile-sonnet-driver.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | profiles, darn, heddle |
| T18 | **The board README leads a parked entry's title with a parked tag**<br>• Show parked as a code span before the title, as draft is shown | [`readme-parked-tag`](design-readme-parked-tag.md) | darn · speed | landing · Finalize | neve | `B [2]` | 38m<br>38m | board |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **A stop the arbiter holds still reaches the orch**<br>• Hold run-watch and autonomy mail for a stop while its arbiter holds it | [`arbiter-held-stop-notice`](design-arbiter-held-stop-notice.md) | darn · light |  | 3 |  | 5m<br>5m | arbiter, dobby, orch |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): Codex is disabled | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | darn · light | T9 |  |  | 1d<br>2h | codex, claude |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **An agent cannot turn on Remote Control without a click at the machine**<br>• Let an agent or orch ask lym to inject the named remote-control command for a strand | [`agent-rc-on`](design-agent-rc-on.md) |  | 17m<br>17m | orch, creel, reed |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 5h<br>5h | farm, gate |
| E4 |  | **Design round for the closed area: nine questions from the outside-needs survey**<br>• **Parked**: Operator hold (2026-12-07): waits for the operator's design round<br>• Operator answers wait; orch recommendations per question | [`area-design-round`](design-area-design-round.md) |  | 9m<br>9m | process, reed, claude |
