The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/battencli/overviewaccounts.go:30: wrapped break: // Each launch that waits for account room takes a line after the next auto one,
internal/shuttleengine/accountkeeper.go:223: wrapped break: // Waits holds each fresh launch in a task worktree of the hub that waits on this machine for account room,
internal/shuttleengine/accountroom.go:2: line length: // The wait asks the engine again on a backing-off timer, and the engine keeps the wait where an account overview reads it.
internal/shuttleengine/accountroom.go:45: wrapped break: // waitForAccountRoom holds a fresh launch of spec until engine admits it, asking again from accountRoomWaitBase,
internal/shuttleengine/accountroom_test.go:40: wrapped break: // TestRunner_Start_WaitsForAccountRoom pins that a fresh start registers no strand and prepares nothing
internal/shuttleengine/claudeengine/accountverbs.go:273: line length: // Waits are the fresh launches in the hub's task worktrees that wait for account room and asked in the last three minutes.
internal/shuttleengine/claudeengine/doc.go:161: wrapped break: // ReserveLaunchRoom holds a fresh launch in a task worktree on `auto` until an account admits its session,
internal/shuttleengine/claudeengine/doc.go:164: wrapped break: // While no account admits, the session ledger keeps the launch's wait,
internal/shuttleengine/claudeengine/launchroom.go:57: line length: // When it admits, the session is reserved on it for the worktree, the pick is recorded and the worktree's wait is dropped.
internal/shuttleengine/claudeengine/launchroom.go:148: wrapped break: // launchWaits returns the waits for account room the session ledger keeps for the told worktree's hub at now,
