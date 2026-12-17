# Count direct process starts and timer waits in tests

`gate-package-rat-followup-6a6f0c` · Task · enhancement, testkit, gate · draft

Depends on: [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`gate-package-ratchet`](design-gate-package-ratchet.md), [`host-step-one-confinement`](design-host-step-one-confinement.md), [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md)

The gate ratchet (task `gate-package-ratchet`) counts the processes a test starts and its waits through `internal/testkit`, and leaves out two things:

- A process a test starts with `exec.Command` outside git and tmux goes uncounted: about 277 lines in test files across more than 20 packages, most in `cmd/lym`, `internal/reedcli` and `internal/proc`.
- A timer wait inside a `select` or a channel receive goes uncounted.

The arbiter of that run accepted the gap for the run (finding F11 of round 1 at Code-Bouncer), leaving CPU time as the measure of both.
The `costkit` package doc states the gap.

## Work

- Add a counted process start to `internal/testkit` and switch those tests to it.
- Add a counted wait helper for polls and move the existing polls onto it.
- Update the package doc that states the gap.
- Newly counted operations raise package counts over their ratchet baselines; raise those baselines through the stated step the ratchet provides.

A process that production code starts stays out of reach of a test kit.
