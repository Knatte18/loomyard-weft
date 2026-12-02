# A farm run gets SHELL and a UTF-8 locale, so tmux-tier tests pass on the farm

`farm-run-shell-locale` · Task · bug, gate, farm

Depends on: [`farm-tmux-tier-fails`](design-farm-tmux-tier-fails.md)

## Seen (2026-12-02)

`farm-tmux-tier-fails` found why tmux-tier tests fail in bulk on Septim's farm; neither cause is in the sandbox.
Its report is `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`.

- A farm run has no `SHELL`, and `lymfarm-run`'s login shell is `/usr/sbin/nologin`, so tmux starts every first pane with `nologin`;
  the pane exits, the session ends and the test's tmux server exits (`no server running`, `server exited unexpectedly`).
- A farm run has no UTF-8 locale, so tmux writes a tab in `-F` output as `_`, and reed's tab-separated pane lists misparse.

Single real-tmux tests through the real farm runner fail, and pass with `SHELL` and `LANG=C.UTF-8` set.

## Work

- In `internal/farmserve/runner.go`, add `SHELL=/bin/sh` and `LANG=C.UTF-8` to the runner's base environment,
  so a sent entry can still override them.
- Pin both in `TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne`.
- Prove it on Septim's farm with 1 `lym gate test --tier 2 ./internal/reedengine --host farm` call
  (or the farm choice the build offers), and record the pass and fail counts in the change description.
