# Make tier 2 pass whole on the farm

A whole-package tier 2 run on the farm failed in `internal/reedengine`, `internal/loomcli` and `internal/farmserve`.
Each failure came from the farm run's environment, not from a fault in the code under test.

## What changes

- **Farm shell.**
  The farm runner now starts a run's commands with `SHELL=/bin/bash` instead of `/bin/sh`.
  `/bin/sh` is dash on the farm, which runs the last command of a `-c` string as a child and stays the pane's process.
  Tmux's `#{pane_current_command}` then never names the command, and `TestStatus_ReportsOwnWindowStrandsFromTheSessionListing` failed.
  Bash replaces itself with that command.
  `TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne` pins the new value, and the `farmserve` package doc says so.
- **No-user-bus cap error.**
  `proc.CapProcessMemory` now returns early on Linux when the environment names no user bus, without spawning `busctl`.
  Its error wraps the new `proc.ErrNoUserBus` beside `proc.ErrMemoryCap`, so a caller tells a host that never caps from a cap that failed.
- **Reed's cap warning.**
  When the pane cap's error wraps `proc.ErrNoUserBus`, reed logs "the pane runs with no memory cap" at Info instead of Warn.
  A farm run has no user bus, and the Warn line reached stderr beside a verb's JSON envelope, which a `loomcli` test parses.
  Any other cap failure, such as a user manager that refuses the scope or a missing `busctl`, still logs at Warn.
- **Account-reading driver tests.**
  `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` and `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver`
  used to read the machine's real Claude account registry, so they failed on a host without a registered account.
  They now seed their own registry and login under a fresh `HOME` and `XDG_STATE_HOME` through the new `loggedInAccountEnv` helper,
  so they no longer read the machine's registry.
  The integration test is no longer parallel, since it sets those variables in its own process.
- **Nested runner test.**
  `TestRunnerMode` starts a runner inside a run, which on the farm already is one, and its nested runner exits 1.
  Its only change is the expected `SHELL` value; the test gate keeps it off the farm.

## Design decisions

- The no-memory-cap line is quieted only for a host with no user bus, because such a host never caps a pane and the line is its normal state.
  A cap that fails on a host that has a user bus is still a fault and still warns, so the line can still reach a JSON-parsing caller then.
- A test that reads the machine's real registry is not hermetic, so the account-reading tests seed their own, with no skip or farm exclusion.
- `loggedInAccountEnv` writes a credentials file alone, since the two tests launch a stub provider.
  A test that needs a live Claude login would not pass with it.

## To check by hand

- The farm was switched off while this change was made, so nothing here ran on it.
  Run `./internal/reedengine` and `./internal/loomcli` on the farm once it is on again,
  and confirm `TestStatus_ReportsOwnWindowStrandsFromTheSessionListing` and the JSON-envelope test pass.
- `internal/reedengine/panememory.go:56`: only the no-user-bus cap failure is quieted.
  Decide whether every cap failure should log at Info so none reaches a verb's JSON output.
- The `battencli` tests that fail the same way on the farm are not touched here.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve

The change also reaches `proc.CapProcessMemory`, which now returns `ErrNoUserBus` early for every caller, including `internal/testkit/tmuxrec`,
and reed's pane cap logging.
The `SHELL` change applies to every command a farm run starts.
