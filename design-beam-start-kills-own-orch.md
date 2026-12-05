# lym beam start relaunching the orch from the orch's own pane leaves the hub with no orch

`beam-start-kills-own-orch` · Task · bug, orch, reed · running · Code-Burler-Review

## Seen (2026-12-05)

The orch ran `lym beam start` from its own pane while `beam.account` named B and the orch ran on account A.
`lym beam start` relaunched the orch on account B and removed the old orch strand first.
That killed the pane and the `lym beam start` inside it (exit 137) before the new session launched; the watcher saw the strand gone and exited, so no orch was left.
The operator restarted the orch by hand from a terminal outside tmux.

## Operator decision (2026-12-05)

The relaunch on the account `beam.account` names, and the old orch being ended for it, are fine.
The fault is that no new orch was started: a relaunch always ends with an orch running, whoever called it and from where.

## Idea

The relaunch runs where its caller's death does not stop it, such as in the supervisor or a detached process, or it launches the new orch before it removes the old strand;
the watcher does not exit while a relaunch it belongs to is under way.