# Give every farm run SHELL=/bin/sh and LANG=C.UTF-8

Real-tmux tests fail in bulk on Septim's farm, and the cause is the run's environment, not the sandbox.
The runner's base environment held only `PATH`, which broke tmux in two ways:

- A run has no `SHELL`, and the run user `lymfarm-run` has `/usr/sbin/nologin` as its login shell.
  Tmux starts a session's first pane with `SHELL` or else the login shell, so the pane exited at once.
  The session ended and the test's tmux server went with it (`no server running`, `server exited unexpectedly`).
- A run has no UTF-8 locale, so tmux wrote a tab in `-F` output as `_`, and reed's tab-separated pane lists misparsed.

`runRequest` in `internal/farmserve/runner.go` now starts each command's environment with `SHELL=/bin/sh` and `LANG=C.UTF-8`, after `PATH`.
They are constants, `runShell` and `runLocale`.
`internal/farmserve/doc.go` and the `runRequest` comment describe the new base.

## Design decisions

- Both variables sit in the base environment, before the caller's sent entries, so a sent entry can still override them.
  The attempt's final override set is unchanged.
## Tests

`TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne` now pins `SHELL` and `LANG` in the environment a command sees.
The test builds its own `lymfarm` binary with `lymbin.BuildFarm` and observes the environment inside its namespaced run.
By reading the code, the new assertions would fail against a runner that sets only `PATH`; no such run was made.
The runner's environment is observable only inside that binary, so no narrower seam was added.

## To check by hand

No run on Septim's farm was made for this change: the farm runs the installed `lymfarm`, not this branch's build, so a run before the merge would measure the old runner.
After this is deployed, run a whole real-tmux package on the farm, for example `./internal/reedengine`, and confirm that its tmux tests pass.
No pass or fail counts are recorded here.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
