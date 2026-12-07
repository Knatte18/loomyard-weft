verdict: fixed

## Parent changes

## Fixes

- 2909b1749 — `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` failed on `docs/research/reed/tmux-control-mode-probe`, the study package main's e121e8205 added: its test spawns tmux through `exec.Command` and runs under `tmuxkit.Main`, never git. Added a directory entry for it to `allowedNonHermetic` in `cmd/lym/hermeticenv_test.go`, beside the other tmux-only packages; the test passes in tier2.
