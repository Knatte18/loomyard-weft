# lym beam start run from the orch's own pane kills that pane when it relaunches the orch on another account

`beam-start-kills-own-orch` · Note · bug, orch, reed

## Seen (2026-12-05)

The orch ran `lym beam start` from its own pane while `beam.account` named B and the orch ran on account A.
`lym beam start` relaunched the orch on account B and removed the old orch strand first.
That killed the pane and the `lym beam start` inside it (exit 137) before the new session launched; the watcher saw the strand gone and exited, so no orch was left.
The operator restarted the orch by hand from a terminal outside tmux.

## Idea

When the caller is the orch strand it would replace, `lym beam start` launches the new orch before it removes the old strand, or it refuses and names the way forward;
either way a hub never ends up with no orch.