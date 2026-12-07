# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-07 12:18 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **The autonomy module offers draft releases to the orch instead of releasing them** | [`autonomy-draft-release-orch`](design-autonomy-draft-release-orch.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 55m<br>55m | dobby, orch, stencil |

## Enhancements (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) |  | 52m<br>52m | dobby, creel |
| E4 |  | **Dead code: stopclass rowNames.name has no caller from a main** | [`dead-stopclass-rownames-name`](design-dead-stopclass-rownames-name.md) |  | 0m<br>0m | orch |
| E5 |  | **Dead code: stopclass rowNames.text has no caller from a main** | [`dead-stopclass-rownames-text`](design-dead-stopclass-rownames-text.md) |  | 0m<br>0m | orch |
| E6 |  | **Dead code: stopclass rowNames.cell has no caller from a main** | [`dead-stopclass-rownames-cell`](design-dead-stopclass-rownames-cell.md) |  | 0m<br>0m | orch |
| E7 |  | **Dead code: driftengine.JudgeAskParentKeyName has no caller from a main** | [`dead-drift-judge-ask-keyname`](design-dead-drift-judge-ask-keyname.md) |  | 0m<br>0m | drift |
| E8 |  | **Dead code: loomengine.DiscussionInteractiveKeyName has no caller from a main** | [`dead-loom-discussion-keyname`](design-dead-loom-discussion-keyname.md) |  | 0m<br>0m | loom |
| E9 |  | **Dead code: loomengine.RaddleAutoApproveKeyName has no caller from a main** | [`dead-loom-raddle-approve-keyname`](design-dead-loom-raddle-approve-keyname.md) |  | 0m<br>0m | loom |
