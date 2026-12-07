# P0 Root: entries under no project

Rendered 2026-12-07 19:15 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Stop farm tiers rerunning in full locally when a test is skipped for a missing tool or capability** | [`farm-uv-go-tiers`](design-farm-uv-go-tiers.md) | darn · solid | halted · Code-Bouncer | neve | `B [2]` | 1h<br>38m | gate |
| T5 | **Stop reed status bars starting a lym process on every refresh** | [`reed-status-bar-cost`](design-reed-status-bar-cost.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | reed |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shells killed in runs leave core dumps the desktop crash handler processes** | [`test-dash-core-dumps`](design-test-dash-core-dumps.md) | darn · solid | T16<br>T17<br>T4 |  |  | 2h<br>1h | gate |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Gate package time budget fails under host load with every test passing** | [`gate-budget-host-load`](design-gate-budget-host-load.md) | darn · solid | T16<br>T17<br>T1<br>T4 |  |  | 1h<br>47m | gate, farm |

## Research (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  |  | 1d<br>3h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) | T5 |  | 39m<br>39m |  |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Bounce-budget halt hides the failed Code-Burler-Fix gate behind it** | [`burler-fix-gate-halt-reason`](design-burler-fix-gate-halt-reason.md) |  | 49m<br>49m | shed, burler |

## Enhancements (5)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Claude Code's status line starts a lym process on every refresh** | [`claude-statusline-cost`](design-claude-statusline-cost.md) |  | 39m<br>39m |  |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  | 1h<br>1h | reed |
| E4 |  | **Cut the per-refresh cost of Claude Code's status line** | [`reed-status-bar-followup-1469d0`](design-reed-status-bar-followup-1469d0.md) |  | 15m<br>15m | claude, reed |
| E5 |  | **Measure hub load before and after the pushed reed status bars** | [`reed-status-bar-followup-458f2e`](design-reed-status-bar-followup-458f2e.md) |  | 15m<br>15m | reed |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 8m<br>8m | gate |
