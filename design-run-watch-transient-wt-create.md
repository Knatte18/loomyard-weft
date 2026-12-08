# Run watch forwards a transient Worktree-Create failure the batten driver retries on its own

`run-watch-transient-wt-create` · Note · bug, batten, orch

Imported from [issue #425](https://github.com/Knatte18/loomyard/issues/425).

A run watch line reached the orch as an autonomy run-watch forward while the batten driver was still settling the stop itself.

Seen: a released task's batten run failed at Worktree-Create because origin was briefly unreachable when the start wrote the task's owner to the board ("a start records this machine as the task's owner, which needs origin (board: origin is unreachable, so the owner write was not pushed ..."). The orch got a run-watch forward for that failure, then a second one 19 s later reading "paused; batten paused at Worktree-Create; child none". The driver retried on its own and the run was in Run-Shed moments later. A hand pass from the orch (lym batten run <slug>) was refused with "a batten driver already drives this run".

Both forwards asked nothing of the orch and reported a stop the driver settled itself, so they are noise in the orch's pane and in the operator's.

Expected: no run-watch line, and no autonomy forward, for a stop the live batten driver retries itself, such as a transient origin failure at Worktree-Create. A line only once the retries give up, or the stop needs the orch.