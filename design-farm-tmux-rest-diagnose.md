# Diagnose what the farm tmux fix leaves open

`farm-tmux-rest-diagnose` · Task · bug, gate, farm · starting · Worktree-Create

Depends on: [`farm-run-shell-locale`](design-farm-run-shell-locale.md)

## Seen (2026-12-02)

`farm-tmux-tier-fails` (report `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`) left these open:

- No whole package ran on the farm, so whether `SHELL` and a UTF-8 locale clear every failure of the trial is not measured.
- `TestRunnerMode` and `TestSmokeStatusStrandAcrossDriverSeeds`, both in the trial's failure list, were not run.
- A `reedengine.test` binary idled on the farm for over 16 minutes; what held it was not found.
- What ends `lymfarm` with signal 11 in Septim's kernel log was not traced.

## Work

Diagnose and report only; change no lym code.
The report goes in `docs/research/gate/`, and each finding that needs a fix is named as a proposed fix.

- Septim's WSL2 is reached as root with `ssh -p 2222 root@septim.lan`.
  Never touch the farm's own tmux session `lymfarm` (socket `/tmp/tmux-0/default`), and never stop `lymfarm` without asking the parent.
- Run any sampler or long watch loop with `run_in_background`, bounded to what it watches; never block the session on one.

## Cap

- 2 `lym gate test --tier 2` calls on the farm, each naming one tmux-tier package (`./internal/reedengine`, then one more the first run points at).
- 1 `lym gate test --tier 1` call on the farm naming `./internal/farmserve` and the filter `TestRunnerMode`.
- At most 10 runs of a single test (one `-run` filter each) on Septim over SSH, for the idle binary and the signal 11.
