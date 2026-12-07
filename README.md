# Board

Rendered 2026-12-07 17:36 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **6** | **A** | **auto** | `6` |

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

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Trial a Python hub gate run on the septim farm**<br>• One darn run on pyt with its gate calls on the real septim farm | [`pyt-septim-farm-trial`](design-pyt-septim-farm-trial.md) | darn · research | landing · Finalize | neve | `B [2]` | 7h<br>1h | farm, gate |
| T12 | **Farm pair warns when a Python hub prime has no venv to read the toolchain from** | [`farm-pair-venv-warning`](design-farm-pair-venv-warning.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | gate, farm |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (3)

[`autonomy`](design-autonomy.md) · Age 2d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) | darn · light | landing · Finalize | neve | `B [2]` | 6h<br>6h | dobby, creel |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The autonomy module and the dobby stop spending the orch and piecers on stops with nothing to settle** | [`autonomy-mail-noise`](design-autonomy-mail-noise.md) | darn · light | T7 |  |  | 1h<br>1h | dobby |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Lym-side nudge-and-await for the stops the dobby does not nudge first** | [`nudge-reply-read-followup-5daf36`](design-nudge-reply-read-followup-5daf36.md) |  | 28m<br>28m | dobby, creel |

## [P4 TypeScript support in lym through the language table](project-typescript.md) (4)

[`typescript`](design-typescript.md) · Age 5h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T14 | **Language-neutral card seeds, the typescript-test-files scope kind and the typescript row** | [`typescript-scope-row`](design-typescript-scope-row.md)<br>[Sketch](decision-typescript-scope-row.md) | darn · light | landing · Finalize | neve | `B [2]` | 5h<br>5h | gate, parsers |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | T14 |  |  | 5h<br>1h | farm, gate, pattern |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15<br>T14 |  |  | 5h<br>5h | gate, loom, stencil, darn, docs |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T14<br>T15 |  |  | 5h<br>5h | quarry, parsers, gate, docs |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (2)

[`closed-area`](design-closed-area.md) · Age 11d · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **What lym under Landlock may reach outside its area is a configured list, extended per hub**<br>• Area panes print bashrc permission denied; give area shells their own rc | [`area-shell-bashrc`](design-area-shell-bashrc.md) | darn · solid | landing · Finalize | neve | `B [2]` | 9h<br>1h | reed, process |

### Research (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) | T2 |  | 1d<br>1h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (9)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **TestGateRedFirst_Dotnet fails on an Internal CLR error in the fixture build**<br>• Upkeep tier1: the base build exited 134 before any test ran | [`redfirst-dotnet-clr-crash`](design-redfirst-dotnet-clr-crash.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 2h<br>2h | gate, dotnet |
| T10 | **lym reads /proc/<n>/cgroup millions of times, the creel daemon most** | [`proc-cgroup-reads`](design-proc-cgroup-reads.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | creel |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Stop reed status bars starting a lym process on every refresh** | [`reed-status-bar-cost`](design-reed-status-bar-cost.md) | darn · solid |  | 1 |  | 2m<br>2m | reed |

### Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Stop farm tiers rerunning in full on the local machine when uv is missing** | [`farm-uv-go-tiers`](design-farm-uv-go-tiers.md) | darn · solid | T12 |  |  | 4m<br>4m | gate |
| T11 | **An area Claude session gets its own state home without moving lym state** | [`area-claude-state-home`](design-area-claude-state-home.md) | darn · light | T2 |  |  | 1h<br>13m | reed |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shells killed in runs leave core dumps the desktop crash handler processes** | [`test-dash-core-dumps`](design-test-dash-core-dumps.md) | darn · solid | T3<br>T14<br>T15<br>T16<br>T17<br>T8<br>T12<br>T4 |  |  | 56m<br>4m | gate |

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>1h | codex, claude |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Rerun a crashed shared build in lym gate test** | [`redfirst-dotnet-followup-6eba2d`](design-redfirst-dotnet-followup-6eba2d.md) |  | 0m<br>0m | gate |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  | 13m<br>10m | reed |
