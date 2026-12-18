# A dead dobby goes unnoticed and the queue stands still

`dobby-death-unnoticed` · Note · bug, dobby, orch

## Seen

On 2026-12-18 the prime's dobby logged its last line at 08:18Z and was gone by 09:20 local.
That was when the orch session was relaunched and the OOM killer hit test processes.
Nothing started it again.
For 2h20m the runs already going landed on their own through their batten loops,
but no landed run was cleared and no released task started, so the queue stood still.
`lym beam status` showed `dobby prime: not running` and every landed run still `running · Finalize`.
The orch's watcher was live the whole time and raised nothing.
A manual `lym beam start` brought the dobby back.

## Idea

When the prime's dobby is gone, lym notices within minutes and starts it again, or mails the orch once.
That check runs in the orch's watcher, which already runs, so the check costs no new process.
The dobby's log records why the previous one ended when the cause can be known, such as a signal or an OOM kill.
