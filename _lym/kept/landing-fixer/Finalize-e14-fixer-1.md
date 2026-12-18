verdict: fixed

## Parent changes

## Fixes

- 4acfb3bf6 tenting: a write probe counts no write a private place takes — under v0.13.0's private /tmp, the write probe judged the missing `/tmp/tmux-<uid>` writable at the start's own tmpfs, so every tented start was refused; the probe now prints the device and inode of the file it judged each path at, and the check counts a path only when that file is the host's file at the same path, or when either identity cannot be read. The agent-policy hub test gains a missing `/tmp/tmux-<uid>` path that must not count and a missing worktree path that must.
- 316335d6f creelcli: the broker smoke test's fitted policy drops the private /tmp's connect — the test's hermetic tmux server binds under lym's temp root, which the shipped private /tmp's connect reaches, so the socket check refused every brokered start; the fitted policy's private /tmp connects to none, and creel and the farm keep the connect of their own grants. TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker passes on this machine.
