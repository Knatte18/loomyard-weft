# reed Down kills the hub-shared tmux server on an unlocked empty check

`reed-down-kills-shared-server` · Task · bug, reed · starting · Worktree-Create

`internal/reedengine/lifecycle.go:921-935`: after killing its own session, `Down` runs `list-sessions` and, when it is empty or errors, runs `kill-server` and then force-kills every tmux process on the socket. The socket is shared by every worktree of the hub, but the op lock `Down` holds is per worktree (`lock.go:237`), so nothing orders the check against a sibling worktree booting its session; the sibling's fresh session dies during the wait of up to 15 seconds, and a transient `list-sessions` error kills live siblings too.

The doc comment at `lifecycle.go:871-872` says Down kills only the session, never the server, which the code contradicts.

Fix in one line: hold a hub-wide lock across the check and the kill, and across a session boot, and treat a listing error as do nothing.