# reedengine tests type tmux answers by hand into fakeTmux

`reed-faketmux-stand-in` · Task · enhancement, reed, testkit · running · Code-Burler-Review

## Seen (2026-12-01)

`internal/reedengine`'s tests drive a hand-written `fakeTmux` that types tmux's answers by hand, across many test files.
`creel-daemon-idle-cpu` (`b3823ba6e`) added more cases on it in `serverpanes_test.go`.
`pattern/PATTERN-test-stand-ins.md` says a test drives the real module and that no change adds such a stand-in.

## Idea

Move the cases that check tmux's answers onto the real tmux in the tmux tier, and keep `fakeTmux` only where the real one cannot be driven into the case, or remove it.

## Time cap (operator, 2026-12-02)

The moved cases share tmux servers and sessions where they can, so the tmux tier's run of `internal/reedengine` grows by no more than 30 seconds.
The change description states the package's tmux-tier time before and after.
