# P0 Root: entries under no project

Rendered 2026-12-08 09:31 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1d<br>17h | codex, claude |
| R3 |  | **Measure the lym process load once reed status bars are pushed** | [`reed-bar-load-after`](design-reed-bar-load-after.md) |  | 14h<br>13h |  |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Drift judge guard blames the judge for changes outside its work and offers no way to accept them** | [`drift-judge-guard-misattributes`](design-drift-judge-guard-misattributes.md) |  | 0m<br>0m | drift |
| B2 |  | **loom decision add: a --decision that opens with a code fence breaks the record's section check** | [`decision-add-leading-fence`](design-decision-add-leading-fence.md) |  | 0m<br>0m | loom, parsers |
| B3 |  | **Prime dobby also drives a beam's member runs and reports 'a batten driver already drives this run' every pass** | [`prime-dobby-drives-beam-members`](design-prime-dobby-drives-beam-members.md) |  | 0m<br>0m | dobby, batten |

## Enhancements (5)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym side of tenter network confinement: policy, alerts and the channels tenter cannot see**<br>• lym writes the network and env policy for each tenter start, watches tenter alerts, and closes exfil channels outside the network. | [`area-network-policy`](design-area-network-policy.md) | E3 |  | 17m<br>0m | shuttle, claude |
| E2 |  | **Arbiter holds a decision escalation the parent has already settled** | [`parent-overrides-arbiter-hold`](design-parent-overrides-arbiter-hold.md) |  |  | 0m<br>0m | arbiter, loom |
| E3 |  | **Take the area kernel out of lym and call tenter** | [`area-to-tenter`](design-area-to-tenter.md) |  |  | 16h<br>45m | reed, config |
| E4 |  | **Raddle splits a Sketch into too many, too small tasks** | [`raddle-fewer-larger-tasks`](design-raddle-fewer-larger-tasks.md) |  |  | 0m<br>0m | stencil, shed |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  |  | 14h<br>14h | gate |
