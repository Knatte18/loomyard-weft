# A defer reply to a hard orch cycle is dropped without telling the orch

`orch-refused-defer-silent` · Task · bug · starting · Worktree-Create

Depends on: [`orch-watcher-stale-thresholds`](design-orch-watcher-stale-thresholds.md)

From the related part of issue #464.

A `defer` reply to a hard or requested cycle is ignored by the orch watcher (`readReplies` in `internal/orchengine/watcher.go`), which only logs it.
`lym creel post --reply <id> defer` still answers `ok: true`, since the post confirms delivery alone and the watcher reads the reply later.
The orch so believes the cycle is deferred until the handoff times out.

The fix tells the orch that its defer was refused.
A mail from the watcher during the note phase starts another turn, which the note gate and the following `/clear` or `/compact` must allow for.
The run picks the way to tell the orch and keeps that interplay working.