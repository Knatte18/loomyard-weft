# Detect a _tenter/ change at the Bolt pull

`tenter-config-di-followup-606710` · Task · enhancement, fabric, shuttle, config

Depends on: [`reed-replay-rewrap`](design-reed-replay-rewrap.md), [`daemon-in-tent`](design-daemon-in-tent.md), [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md), [`fresh-hub-reconcile-notice`](design-fresh-hub-reconcile-notice.md)

Two fabricengine gaps left by the closed-area runs, built in one run.

## Detect a _tenter/ change at the Bolt pull

A Bolt pull that brings in a change to `_tenter/` is caught only at the next launch's or restart's tenter check start
(`Runner.checkTenterStart` in `internal/shuttleengine/tenter.go`), which refuses and stops with `tenter approve` as the way forward.
Running sessions keep the policy approved at their start.

Give fabricengine's Bolt pull paths (`Pull` and `PullThenCommitWritten`) a changed-paths result.
Each pull caller reads it above fabric and, when the `_tenter/` directory changed,
tells the orch the tenter approve line, so lym stops cleanly with the approval as the way forward.

## No detached pusher inside a tent

`fabricengine.SpawnDetachedPush`, which a fabric commit and a status push call, starts a detached pusher with no check for a tent.
A lym verb a tented agent runs that commits records through fabric so starts a pusher inside the tent, where it ends with the session.
The board and run pushers already start none inside a tent (`tenting.Inside`) and leave the start to the dobby tick.

Give `SpawnDetachedPush` the same check: return nil inside a tent, so the dobby tick or the next unconfined push carries the commits.
`internal/tenting` imports nothing above fabric, so fabricengine may import it; the test fits a fabric broad flow test.
