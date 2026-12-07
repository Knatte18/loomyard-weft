# P0 Root: entries under no project

Rendered 2026-12-07 18:29 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Stop reed status bars starting a lym process on every refresh** | [`reed-status-bar-cost`](design-reed-status-bar-cost.md) | darn · solid | Darn-Write | neve | `B [2]` | 55m<br>49m | reed |
| T11 | **An area Claude session gets its own state home without moving lym state** | [`area-claude-state-home`](design-area-claude-state-home.md) | darn · light | landing · Finalize | neve | `B [2]` | 2h<br>1h | reed |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Stop farm tiers rerunning in full locally when a test is skipped for a missing tool or capability** | [`farm-uv-go-tiers`](design-farm-uv-go-tiers.md) | darn · solid | T12 |  |  | 57m<br>1m | gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shells killed in runs leave core dumps the desktop crash handler processes** | [`test-dash-core-dumps`](design-test-dash-core-dumps.md) | darn · solid | T15<br>T16<br>T17<br>T12<br>T4 |  |  | 1h<br>57m | gate |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Gate package time budget fails under host load with every test passing** | [`gate-budget-host-load`](design-gate-budget-host-load.md) | darn · solid | T15<br>T16<br>T17<br>T12<br>T1<br>T4 |  |  | 52m<br>0m | gate, farm |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>2h | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Bounce-budget halt hides the failed Code-Burler-Fix gate behind it** | [`burler-fix-gate-halt-reason`](design-burler-fix-gate-halt-reason.md) |  | 2m<br>2m | shed, burler |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  | 1h<br>46m | reed |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T8 | **TestGateRedFirst_Dotnet fails on an Internal CLR error in the fixture build**<br>• Upkeep tier1: the base build exited 134 before any test ran | [`redfirst-dotnet-clr-crash`](design-redfirst-dotnet-clr-crash.md) |  | 2h<br>2h | gate, dotnet |
