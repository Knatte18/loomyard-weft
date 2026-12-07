# P2 Full autonomy: lym and the orch settle stops without the operator

Rendered 2026-12-07 11:42 UTC; every age below is as of then.
Under: [Board](README.md).

[`autonomy`](design-autonomy.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-12-05)

Group the work that makes full autonomy hold: the arbiter, tackler and piecer settling stops, landing reruns, knock-offs, triage at full and what reaches the operator on Slack.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Board config names the bundled-fixes project in a structured key** | [`bundled-fixes-project-key`](design-bundled-fixes-project-key.md) | darn · light | starting · Worktree-Create | neve |  | 1h<br>1h | dobby |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **The autonomy module offers draft releases to the orch instead of releasing them** | [`autonomy-draft-release-orch`](design-autonomy-draft-release-orch.md) | darn · solid |  | 2 |  | 19m<br>19m | dobby, orch, stencil |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **lym reads a nudge reply itself instead of a piecer reading the creel journal** | [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md) |  | 16m<br>16m | dobby, creel |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **The answerer, level drops per item, and one orch prompt at every level** | [`autonomy-answerer`](design-autonomy-answerer.md)<br>[Sketch](decision-autonomy-answerer.md) |  | 20h<br>18h | dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern |
