# Report what the farm shell and locale fix leaves open

Adds `docs/research/gate/farm-tmux-rest-2026-12-02.md`, a diagnosis report; no code changes.
It measures four points the earlier tmux report left open, on Septim after `SHELL=/bin/sh` and `LANG=C.UTF-8` were set.

- **`internal/reedengine`:** one failure remains, and `SHELL=/bin/sh` causes it.
  Dash runs the last command of `sh -c bash` as a child, so a pane's `#{pane_current_command}` stays `sh`.
  The test passes with `SHELL=/bin/bash`; the report proposes that value.
- **`internal/loomcli`:** five failures from two causes outside tmux, a farm run with no registered Claude account
  and a memory-cap warning that reaches a test's JSON parse.
  `TestSmokeStatusStrandAcrossDriverSeeds` passes.
- **`TestRunnerMode`:** eleven subtests fail because the runner starts inside a farm run that is already sandboxed.
  The two pinned variables reach the command, so the earlier fix holds.
- **Idle `reedengine.test` and signal 11 of `lymfarm`:** neither reproduced.
  The kernel's signal 11 lines come from a glibc child whose `execve` failed after the old image was gone, not from `lymfarm`.
  The report proposes a trace to name it.

## Design decisions

The report names each fix as a proposal and changes no code.
The idle binary is explained by an inference, stated as one, because the old environment could not be reproduced.

## Merge danger

**Door:** two-way
**Blast radius:** docs
