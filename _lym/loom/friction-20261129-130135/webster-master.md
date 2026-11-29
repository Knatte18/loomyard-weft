# Webster run: fabric core move, part 4 (batch 01)

The batch 01 fork reported that its batch gate exited 1 on one tier0 failure outside any test:
`internal/testkit/tmuxrec` reported leftover tmux and bash processes from tests named like `TestSmokeLifecycle` and `TestWatchdogReap`.
The fork judged it unrelated, since its cards change nothing there and start no tmux, and did not rerun the gate.
The batch recorded as `done`.
