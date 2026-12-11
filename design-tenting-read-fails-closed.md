# A shuttle config that fails to load leaves gate runs and lym claude outside tenter

`tenting-read-fails-closed` · Task · bug, gate, shuttle · running · Code-Burler-Review

Two gatecli fixes: gate runs and `lym claude` stay confined when the shuttle config fails to load,
and a gate run prints its Go notices only on a Go hub.

## Tenting read fails closed

### Why

The gate's tenting check (`internal/gatecli/tenting.go`) and `claudecli`'s `operatorLaunchInTenter` (`internal/claudecli/machine.go`)
read `shuttle.tenting` through `shuttleengine.LoadConfig`.
When that load fails they warn and run the gate's shells, or the operator session, outside tenter.
A worktree file the load refuses, such as one that sets `shuttle.tenting` or holds a YAML error,
so turns confinement off for that worktree's gate calls run by an unconfined driver.

### What to build

- With the hub's default layer saying the switch is on, a load that fails on an upper layer still confines,
  or refuses the call naming the way forward, instead of running outside tenter.

## Go notices on a non-Go hub

### Why

Seen in the TypeScript sandbox hub trial (`docs/research/typescript-hub-trial.md`), 2026-12-11.
Every vitest tier run on the TypeScript hub printed `gate test: tier0 builds with GOFLAGS="-trimpath", ... a test locates its repository from its working directory or go.mod ...`,
and ended with `gate test: started 0 test binaries in tier0`.
gateslot adds `-trimpath` to `GOFLAGS` for every tier whatever the hub language,
and `trimpathLine` (`internal/gatecli/tiers.go`) prints from that env.
The agent reading the output is told about go.mod in a project with none.

### What to build

- Print the trimpath line and the test-binaries line only where the hub language row builds Go.
