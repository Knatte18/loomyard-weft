# A farm run gets SHELL and a UTF-8 locale, so tmux-tier tests pass on the farm

`farm-run-shell-locale` · Note · bug, gate, farm

Depends on: [`farm-tmux-tier-fails`](design-farm-tmux-tier-fails.md)

## Seen (2026-12-02)

`farm-tmux-tier-fails` found why tmux-tier tests fail in bulk on Septim's farm; neither cause is in the sandbox:

- A farm run has no `SHELL`, and `lymfarm-run`'s login shell is `/usr/sbin/nologin`, so tmux starts every first pane with `nologin`;
  the pane exits, the session ends and the test's tmux server exits (`no server running`, `server exited unexpectedly`).
- A farm run has no UTF-8 locale, so tmux writes a tab in `-F` output as `_`, and reed's tab-separated pane lists misparse.

Single real-tmux tests through the real farm runner fail, and pass with `SHELL=/bin/bash LANG=C.UTF-8`.
The report is in `docs/research/gate/` once that run lands.

## Idea

The farm runner's base environment for every run sets `SHELL=/bin/bash` and `LANG=C.UTF-8`,
and a test pins that a farm run's environment carries both.
