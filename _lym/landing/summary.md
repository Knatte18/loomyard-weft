# Give every farm run SHELL=/bin/sh and LANG=C.UTF-8

Real-tmux tests failed in bulk on the Septim farm for two reasons in the run environment, as `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md` reports:

- A farm run had no `SHELL`, and the run user's login shell is `/usr/sbin/nologin`.
  tmux started every first pane with `nologin`, so the pane exited, the session ended and the test's tmux server went with it.
- A farm run had no UTF-8 locale, so tmux wrote a tab in `-F` output as `_`, and reed's tab-separated pane lists misparsed.

## Change

- `internal/farmserve/runner.go`: the runner's base environment for builds and commands now holds `SHELL=/bin/sh` and `LANG=C.UTF-8` beside `PATH`, as the named constants `runShell` and `runLocale`.
  They sit in the base, not in the final override set, so an entry the caller sends still replaces either one.
- `internal/farmserve/doc.go` states the new base environment.
- `TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne` pins both values in a command's environment.
  It fails on the old runner, whose base held only `PATH`.

## Design decisions

- No farm measurement is part of this change.
  The farm runs the `lymfarm` installed beside the caller's `lym`, not a build of this branch, so a farm run before landing measures the old runner.
  The pass and fail counts of whole real-tmux test packages on the farm are measured separately, once this fix is deployed there.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
