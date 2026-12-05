# tmuxrec RealTmux session-ends case fails now and then in a landing gate

`tmuxrec-session-ends-flake` · Task · bug, testkit · running · Code-Burler-Review

## Seen (board tidy 20261205T182936Z)

`TestRecordings_RealTmux/session-ends` (tier2, `internal/testkit/tmuxrec`) failed in the landing gate of `orch-resume-skips-role-inject` (`0312ee037`), and passed on a second run of the same head.

## Idea

Find what the case races with and make it hold, or say why it cannot.
