# Board

Rendered 2026-12-06 11:53 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** | _batch_ (default) | _bug_ (default) | **off** | _next_ (machine) | **4** | **A** | **auto** | `7` |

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
| T1 | **Go-kind literal exemptions still reached on a non-Go hub**<br>• four exempt go-kind sites run without their kind chosen | [`go-kind-literal-reach`](design-go-kind-literal-reach.md) | darn · solid | landing · Finalize | neve | `B [2]` | 14h<br>1h | parsers, gate, dotnet |

### Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Python on the gate and in plans: red-first from the JUnit file, and quarry v0.5.0 glyphs in plan checks, citations and card scope** | [`python-gate-plans`](design-python-gate-plans.md) | darn · solid | T1 |  |  | 23h<br>12m | gate, quarry, parsers, docs |

### Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Python on the farm: the uv-python toolchain, uv.lock wheel sends, and docs/python-hub.md** | [`python-farm`](design-python-farm.md) | darn · solid | T3 |  |  | 23h<br>12m | farm, gate, docs |

## [P2 Full autonomy: lym and the orch settle stops without the operator](project-autonomy.md) (0)

[`autonomy`](design-autonomy.md) · Age 22h · Owner `neve`

## [P7 A closed area per hub: one Landlock ABI 9 domain, its supervisor outside](project-closed-area.md) (3)

[`closed-area`](design-closed-area.md) · Age 9d · Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Choosing area or no area is easy: one start verb, a host-shell switch and a warning** | [`area-switch-ease`](design-area-switch-ease.md) | darn · solid | landing · Finalize | neve | `B [2]` | 15h<br>15h | reed, config |
| T11 | **An area states its inside folders and outside reach in one plain contract** | [`area-contract-show`](design-area-contract-show.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 19h<br>1h | cwd, docs |

### Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **A hub daemon a narrowed area session starts runs in that session's narrow domain** | [`area-session-daemon-domain`](design-area-session-daemon-domain.md) |  | 14h<br>14h |  |

## [P0 Root: entries under no project](project-root.md) (7)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Measure every package's test time again, tier2 included, and rank the packages to rewrite** | [`test-time-remeasure`](design-test-time-remeasure.md) | darn · research | Darn-Write | neve | `B [2]` | 1h<br>1h | gate, testkit |
| T9 | **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits<br>• `darn: writer opus[high]` | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · research | Darn-Write | neve | `B [2]` | 16h<br>18m | loom, stencil |

### Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 34m<br>34m | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>18h | farm |

### Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 2h<br>2h | claude |
| E3 |  | **Decision for area-switch-ease: Option (a): from a host shell over an area hub, allow only a plain `lym config area --set enabled=true\|false` (no --layer, --unset, --print, --resolved, editor or reconcile). Write the area module's board file through areaengine.OpenBeneath, following no link under the hub, and run no git commit or push from outside the area, leaving the commit to the next board sync. Refuse every other form with a way forward. Add a test that pins the refusal and the no-git write.** | [`area-switch-ease-ruling-4ae4b2`](design-area-switch-ease-ruling-4ae4b2.md) |  | 29m<br>29m |  |

### Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T5 |  | 12m<br>12m | gate, farm, quarry |
