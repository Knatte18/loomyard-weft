# Board

Rendered 2026-12-07 19:00 UTC; every age below is as of then.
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

## [P1 Python support in lym, with a Python glyph alphabet from quarry](project-python.md) (0)

[`python`](design-python.md) · Age 2d · Owner `neve`

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (1)

[`autonomy`](design-autonomy.md) · Age 2d · Owner `neve`

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Lym-side nudge-and-await for the stops the dobby does not nudge first** | [`nudge-reply-read-followup-5daf36`](design-nudge-reply-read-followup-5daf36.md) |  | 1h<br>1h | dobby, creel |

## [P4 TypeScript support in lym through the language table](project-typescript.md) (3)

[`typescript`](design-typescript.md) · Age 6h · Owner `neve`

### Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **The npm-lock dependency kind, hub and farm side, with the run-preparation seam** | [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md)<br>[Sketch](decision-npm-lock-dependency-kind.md) | darn · light | landing · Finalize | neve | `B [2]` | 6h<br>3h | farm, gate, pattern |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs** | [`typescript-red-first-docs`](design-typescript-red-first-docs.md)<br>[Sketch](decision-typescript-red-first-docs.md) | darn · light | T15 |  |  | 6h<br>6h | gate, loom, stencil, darn, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Plans cite TypeScript through quarry v0.6.0** | [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md)<br>[Sketch](decision-quarry-typescript-alphabet.md) | darn · light | T16<br>T15 |  |  | 6h<br>6h | quarry, parsers, gate, docs |

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (1)

[`closed-area`](design-closed-area.md) · Age 11d · Owner `neve`

### Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | `parked` **Trial the closed area on the sandbox hub lyt before any real hub**<br>• **Parked**: Operator 2026-12-07: waits a long time; tenter takes over the area<br>• Step-by-step trial of the Landlock area on lyt, way out first | [`area-trial-lyt`](design-area-trial-lyt.md) |  | 1d<br>1h | shed, creel, slack, farm |

## [P0 Root: entries under no project](project-root.md) (11)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Stop farm tiers rerunning in full locally when a test is skipped for a missing tool or capability** | [`farm-uv-go-tiers`](design-farm-uv-go-tiers.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>23m | gate |
| T5 | **Stop reed status bars starting a lym process on every refresh** | [`reed-status-bar-cost`](design-reed-status-bar-cost.md) | darn · solid | halted · Code-Bouncer | neve | `B [2]` | 1h<br>1h | reed |

### Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shells killed in runs leave core dumps the desktop crash handler processes** | [`test-dash-core-dumps`](design-test-dash-core-dumps.md) | darn · solid | T15<br>T16<br>T17<br>T4 |  |  | 2h<br>1h | gate |

### Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Gate package time budget fails under host load with every test passing** | [`gate-budget-host-load`](design-gate-budget-host-load.md) | darn · solid | T15<br>T16<br>T17<br>T1<br>T4 |  |  | 1h<br>32m | gate, farm |

### Research (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  |  | 1d<br>3h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) | T5 |  | 24m<br>24m |  |

### Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Bounce-budget halt hides the failed Code-Burler-Fix gate behind it** | [`burler-fix-gate-halt-reason`](design-burler-fix-gate-halt-reason.md) |  | 34m<br>34m | shed, burler |

### Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Claude Code's status line starts a lym process on every refresh** | [`claude-statusline-cost`](design-claude-statusline-cost.md) |  | 24m<br>24m |  |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  | 1h<br>1h | reed |
| E4 |  | **Cut the per-refresh cost of Claude Code's status line** | [`reed-status-bar-followup-1469d0`](design-reed-status-bar-followup-1469d0.md) |  | 0m<br>0m | claude, reed |
| E5 |  | **Measure hub load before and after the pushed reed status bars** | [`reed-status-bar-followup-458f2e`](design-reed-status-bar-followup-458f2e.md) |  | 0m<br>0m | reed |
