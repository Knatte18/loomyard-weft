# A shuttle config that fails to load leaves gate runs and lym claude outside tenter

`tenting-read-fails-closed` · Note · bug

Depends on: [`worktree-config-no-exec`](design-worktree-config-no-exec.md)

## Why

`gatecli`'s `gateConfinement` and `claudecli`'s `operatorLaunchInTenter` read `shuttle.tenting` through `shuttleengine.LoadConfig`.
When that load fails they warn and run the gate's shells, or the operator session, outside tenter.
A worktree file the load refuses, such as one that sets `shuttle.tenting` or holds a YAML error, so turns confinement off for that worktree's gate calls run by an unconfined driver.

## What to build

- With the hub's default layer saying the switch is on, a load that fails on an upper layer still confines, or refuses the call naming the way forward, instead of running outside tenter.