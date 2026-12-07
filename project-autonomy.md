# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-07 16:18 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 2d · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) | darn · light | Code-Burler-Review | neve | `B [2]` | 4h<br>4h | dobby, creel |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **The autonomy module stops mailing the orch stale draft offers and a waiting agent's turn ends** | [`autonomy-mail-noise`](design-autonomy-mail-noise.md) | darn · light | T7 |  |  | 8m<br>8m | dobby |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **The quiet run notice still starts a piecer before the dobby nudge** | [`quiet-notice-before-nudge`](design-quiet-notice-before-nudge.md) | T7 |  | 4m<br>4m |  |
