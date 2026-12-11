# A zombie parent-lock holder reads as live and stalls the queue

`parentlock-zombie-holder` · Task · bug, landing, process · starting · Worktree-Create

`parentlock.ProcessAlive` (`internal/parentlock/store.go:92-98`) decides whether a lock holder, a queue ticket owner, a landing-queue entry or a gate mark leader is live.
It calls `proc.IsAlive`, which sends signal 0, then compares the process start time to the recorded one.
On Linux an exited process that its parent has not yet reaped is a zombie: it still answers signal 0 and `/proc/<pid>/stat` still holds its start time, so it reads as live.
`proc.IsRunning` (`internal/proc/proc_linux.go:31-37`) exists to exclude zombies and is not used here.

A holder that died while its parent has not reaped it keeps the parent lock, and the queue behind it stalls, for as long as the parent leaves it unreaped.
On Windows `proc.StartTime` always returns "", so the recorded and current values always match and a recycled pid reads as the dead holder.

Fix in one line: check `proc.IsRunning` in place of `proc.IsAlive`.
