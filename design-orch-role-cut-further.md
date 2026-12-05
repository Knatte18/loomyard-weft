# The orch role reaches half its start bytes: request pointers only where a run sets the key

`orch-role-cut-further` · Task · enhancement, orch, heddle

Depends on: [`orch-role-render-active`](design-orch-role-render-active.md), [`orch-restart-reread-owed`](design-orch-restart-reread-owed.md), [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md)

## Seen (orch, 2026-12-05)

`orch-role-render-active` aimed at about half the bytes an orch on a loomyard-like hub reads at start, and reached about 18% less: `orch-role.md` from 44,672 to 36,553 bytes, `role-autonomy.md` from 22,472 to 20,545.
Every request pointer (discussion-review, code-review, drift-judge, row reached) still renders on every hub, since each request key may be set per task.

## Idea

Render a request pointer only when the hub or a released task sets its key, read from the hub config and the board, so an orch reads only the request sections it can receive.
Then look for the next largest sections an orch at start rarely needs and move them to files read on demand.