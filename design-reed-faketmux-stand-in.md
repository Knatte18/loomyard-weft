# reedengine tests type tmux answers by hand into fakeTmux

`reed-faketmux-stand-in` · Note · enhancement, reed, testkit

## Seen (2026-12-01)

`internal/reedengine`'s tests drive a hand-written `fakeTmux` that types tmux's answers by hand, across many test files.
`creel-daemon-idle-cpu` (`b3823ba6e`) added more cases on it in `serverpanes_test.go`.
`pattern/PATTERN-test-stand-ins.md` says a test drives the real module and that no change adds such a stand-in.

## Idea

Move the cases that check tmux's answers onto the real tmux in the tmux tier, and keep `fakeTmux` only where the real one cannot be driven into the case, or remove it.
