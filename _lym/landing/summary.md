# Tmux tests pass on the farm: bash shell, quiet busless cap, own account

Three causes kept the tmux test tier from passing whole on the farm machine.

## Farm runs take bash as their SHELL

`internal/farmserve/runner.go` gave every farm run `SHELL=/bin/sh`.
On the farm's distribution that is dash, which runs the last command of a `-c` string as a child instead of replacing itself.
A tmux pane started through it stays `sh` after an `exec`, so `#{pane_current_command}` never names the pane's command,
and `TestStatus_ReportsOwnWindowStrandsFromTheSessionListing` in `internal/reedengine` waited out its deadline.
The runner now sets `SHELL=/bin/bash`.
`TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne` pins the new value, and the package doc says why.

## A host with no user bus logs an uncapped pane at Info

A farm run has no user bus, so reed's pane memory cap always fails there,
and reed logged `the pane runs with no memory cap` at Warn on stderr.
A verb that spawns a pane, such as `lym loom resume`, then printed that line beside its JSON envelope,
and a caller that parses the output as one envelope failed (`TestRecordSeedStuck_ResumeRunsDiscussion/Tapestry`).

- `proc.CapProcessMemory` returns an error wrapping the new `proc.ErrNoUserBus`, beside `ErrMemoryCap`,
  when the environment names neither `XDG_RUNTIME_DIR` nor `DBUS_SESSION_BUS_ADDRESS`.
  It checks this before it looks for `busctl`, so it spawns nothing on such a host.
- Reed logs that case at Info, which the default stderr threshold drops; every other cap failure stays a warning.
- `TestCapProcessMemory_AHostThatCannotReachTheUserManagerIsACapError` covers both causes as table rows,
  and the reed pane-memory test gains a no-user-bus row and asserts the level of every row.

## The driver launch tests bring their own Claude account

`TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` and `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver`
launch a stub provider on the account setting `auto`, which picks among the accounts the machine registers.
They read the registry and logins of the machine running them, so they failed on one that registers none.
A new helper, `loggedInAccountEnv`, gives each test a fresh `HOME` holding account 1 with a credentials file,
and an empty `XDG_STATE_HOME` whose registry seeds itself from that home on its first read.
The subprocess test passes both to each `lym loom start`;
the in-process test sets them with `t.Setenv`, so it no longer runs in parallel.

## Design decisions

- Tests that need a Claude account are made hermetic instead of being held off the farm:
  a test that reads the host's real account registry depends on the host, and a skip on the farm would leave it unrun whenever its tier lands there.
- `TestRunnerMode` gets no change here: it is a tier1 test, and keeping tier1 off the farm is a gate setting outside this change.
- The no-user-bus case is told apart in `proc`, where the bus variables are already read, rather than by reed matching error text.
- `ReseededJacquard`, which failed on the farm after `Tapestry` on the same hub, gets no change of its own;
  it is expected to pass once the warning no longer breaks its sibling.
  The farm runs of `./internal/reedengine` and `./internal/loomcli` that confirm all three fixes wait until the farm is switched on again.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
