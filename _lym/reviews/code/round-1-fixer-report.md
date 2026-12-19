---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "PATTERN-test-speed lets an OS-bound subtest simply not be generated, so the registrations filter by platform and the bodies stay where they are, instead of moving into per-OS files as functions returning lists"
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

### F1: no test skips by design

- `verbfamilies_test.go` gains `boundTo`, `runBound` and the platform variables; a subtest bound to another platform is not generated.
- The strand, window, server and attached-client flows register their OS-bound scenarios through those helpers.
- reedcli's `skipOnWindows` became `runOnPOSIX`, and the POSIX-only CLI lifecycle scenario is appended only off Windows.
- `TestServerSerial_RealTmux`, whose subtests are all POSIX-only, moved to `serverflow_integration_unix_test.go` under `!windows`.
- Every `runtime.GOOS` skip and `skipClientScenarioOffLinux` are gone.
  The skips that name a missing prerequisite remain.
- The pty stubs for non-Linux builds now fail instead of skipping.
  They stay because the unconstrained flow files still compile against them.
- `testCheckTmuxFloorNoProbeOnWindows` stays in `tmuxfloor_test.go` and is generated on Windows only.
- The finding's unverified fact: `GOOS=windows go vet` passes on both packages.
  A darwin vet fails inside `internal/proc`, which this change does not touch.
- No assertion was added, changed or moved.

### F2, F3: reedcli tier0 tests

- `TestCommand_NotAGitRepo` and `TestCommand_Down_IsNotRefusedInBolt` are subtests of the fabric-checkout table,
  now named `TestCommand_RefusesOutsideADrivableWorktree`.
- The unusable-lock-path case is a subtest of `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping`.
- The OOM watch test is a subtest of `TestReportPaneOOMKills`, and the give-up-at-cap test of `TestWaitParentExit`.
- `TestWatchdogDefaultTiming`, a single-case test the finding did not name, is a subtest of `TestDiscoveryWake`,
  which carries its `//testtiming:keep` marker.
- The finding says `TestWaitPIDGone_GivesUpAtCap` carried a keep marker; the marker is on `TestWaitParentExit`, which keeps it.
- The button test is renamed for its verb, and the file header no longer names a round-trip in `smoke_test.go`.

Red checks, each through `lym gate test --tier 0` with the covered code broken, then restored to an empty `git diff`:

- `StatusOutsideAGitRepository`: the error read `BROKENnot a git repository`.
- `DownInBoltIsNotRefused`: down printed the fabric refusal.
- unusable lock path: the envelope was empty.
- OOM watch: two further notices were posted for one kill.
- `GivesUpAtCap`: 4 polls, under the cap of 5.
- default timing: `IdleCycles` read 4, want 3.

### F4: stand-in inventory

- The reed and reedcli rows name the files that hold each stand-in now; the planted board stencil is dropped from its row.
- `docs/research/README.md` does not list the report, so the preamble check does not apply to it.

## Self-check

- fix-code-correctness, MEDIUM, two mouse scenarios became Linux-only through the file rename: fixed as proposed.
  The file has its old name again, and only the ten other scenarios are bound to Linux.
- fix-code-consistency, LOW, the watchdog table's rename left the kept-test list stale: fixed as proposed.
- fix-code-consistency, five tier0 tests left unchecked: each is a table, so no change.
- fix-proposal: no findings.
- The fix-code-consistency fork wrote `.scratch/deleted-tests.txt` against its read-only rule; the file is removed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
