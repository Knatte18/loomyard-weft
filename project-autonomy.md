# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-07 17:19 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 2d · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) | darn · light | landing · Finalize | neve | `B [2]` | 5h<br>5h | dobby, creel |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The autonomy module and the dobby stop spending the orch and piecers on stops with nothing to settle** | [`autonomy-mail-noise`](design-autonomy-mail-noise.md) | darn · light | T7 |  |  | 1h<br>59m | dobby |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Lym-side nudge-and-await for the stops the dobby does not nudge first** | [`nudge-reply-read-followup-5daf36`](design-nudge-reply-read-followup-5daf36.md) |  | 11m<br>11m | dobby, creel |
