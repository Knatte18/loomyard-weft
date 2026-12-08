# P0 Root: entries under no project

Rendered 2026-12-08 08:10 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Account pick: an expired five-hour window counts as full room, and weekly spend weighs in**<br>• The auto account pick reads an expired five-hour window as one the plan lacks and barely weighs weekly spend, so it keeps picking the account with less weekly room. | [`account-pick-absent-window`](design-account-pick-absent-window.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 15m<br>15m | claude |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>16h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) |  | 13h<br>11h |  |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Area grant list sits where the area can write it**<br>• area.grants lives in the hub config, which sessions inside the area can write, so the area could widen its own next start. | [`area-grants-inside-writable`](design-area-grants-inside-writable.md) |  | 1m<br>1m | config |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  | 14h<br>2m | reed |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 13h<br>13h | gate |
