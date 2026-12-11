---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A missing config.worktree is left out only while the common config does not turn extensions.worktreeConfig on. Dropping it whenever it is missing, as proposed, is unsafe in a repository that already has the extension on: git reads a file the session then creates."
  - id: F2
    disposition: fixed-differently
    reason: "The record key is guardedPaths, not guarded_paths, to match the struct's other json tags. The docs also state what the pre-stop check cannot probe (an account resolved since the latest launch, a record with no paths) instead of claiming every writable path leaves the session running."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "A path is reported only when the write succeeds after the chmod, not when the chmod succeeds. A chmod that succeeds outside the write grants then reports nothing, so the unverified chmod behaviour without the namespaces layer does not decide the answer."
  - id: F6
    disposition: fixed-differently
    reason: "The check probes the config.worktree of the records store's main git dir and of every linked worktree's, not the main one and the task's alone. The Runner holds no records checkout path, and listing the store's git dirs from Bolt needs no new wiring."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- **F1** (fixed differently): `dotgit.Geometry.ProgramPaths` leaves out a missing `config.worktree` unless the common config turns `extensions.worktreeConfig` on.
  The refusal's way forward now says to create a missing path before listing it under `read_only`.
  On the unverified fact: I did not read any hub policy; the change does not rest on it.
- **F6** (fixed differently): `dotgit.Geometry.RepositoryProgramPaths` is new, and `guardedPaths` uses it for Bolt.
  On the unverified fact: `Runner` holds no records worktree path.
- **F2** (fixed differently): `RunState.GuardedPaths` is written by the three launch records and probed by `TentingChanged` and `tenterAcceptsRestart`.
  `Runner.Open` writes no run record.
- **F3**: `probeScript` follows a dangling link to its target, bounded against loops.
  The test's not-reported link points into `/etc`, since F4 makes an owned closed directory count as writable.
- **F4** (fixed differently): `probeScript` changes the mode of an owned path that refused the write, retries the write and restores the mode.
  The test's not-reported paths are now `/etc` and `/etc/hosts`.
  No real tenter start was run, with or without the namespaces layer.
- **F7**: reworded the `checkTimeout` comment.
- **F8**: scoped the account settings and credentials to Claude sessions in the study and the README entry.
- **Self-check fixes**: the user's probing checks take one lock, `tenter-probe.lock` in the temp root; an unsearchable owned directory gets `u+wx` or `u+x` for the probe; the restart docs in `shuttleengine` and `orchengine` state what is probed late.
- **Gate fixes**: `shuttlefake_test.go` compares a `Launch` with `reflect.DeepEqual`, since the reviewed change's `Launch.GuardedPaths` stopped it compiling; two comment lines in `run.go` are merged to stay within its length ratchet.
- **Change description**: updated `_lym/landing/summary.md` for the records store, the probe's new cases, the restart check and the lock; `lym loom validate-description` passes.

### Red checks

- `TestGeometry_ProgramPaths`: failed with a missing worktree config always included.
- `TestRunner_StartsSessionsInTenter`: failed with `ProgramPaths` used for Bolt and with the record writer in `run.go` removed.
- `TestRunner_TentingChanged`: failed with `Launch{}` passed to the check.
- `TestWait_UsageLimitSwitchRelaunchesInTheRun`: failed with the recorded paths not probed (the session was ended and relaunched) and with the writer in `accountrelaunch.go` removed.
- `TestConfinement_CheckProbesWrites`: failed with the link following and the chmod branch disabled, and again with `u+w` alone for an unsearchable directory.
- Not red-checked: the writer in `relaunch.go` has no assertion, and the probe lock has no test, since its race cannot be forced from the public surface.

### Gate

`lym gate test --tier 0 --tier 1` over the diff passes on the final tree.

## Self-check

- fix-code-consistency, MEDIUM, the restart claim ignores an account change and an old record: fixed (docs and change description state the bound).
- fix-code-consistency, LOW, `restartOnTentingChange` doc left unchanged: fixed.
- fix-code-consistency, LOW, `orchengine/doc.go` twin: fixed.
- fix-proposal, MEDIUM, same account-change case: fixed, merged with the consistency finding; the proposed other choice, probing the resolved account before the stop, was not made, since `Prepare` writes into the live run's directory.
- fix-proposal, LOW, concurrent checks race on the temporary chmod: fixed.
- fix-code-correctness, LOW, unsearchable directory reads as unwritable: fixed.
- fix-code-correctness, LOW, the same chmod race: fixed, merged.
- fix-code-correctness, LOW, the same restart claim: fixed, merged.

## Disputed

## Deferred

## Rulings
