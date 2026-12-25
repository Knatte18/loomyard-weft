# Give a farm machine a gaming mode with its own list of programs

`farm-gaming-mode` · Task · feature, farm · running · Code-Burler-Review

Depends on: [`farm-explicit-start`](design-farm-explicit-start.md)

## Operator decision (2026-12-25)

lym's farm gets a gaming mode, and each farm machine says for itself what it means there.
What starts it is one general list of programs.
Keep it small: the operator accepts it only while it does not get tangled.

## Why

On a farm machine that is also used for games, most games run well beside a farm on every core, but some do not.
A fixed limit on the farm's cores slows every gate, also while no one plays.

## Wanted

One setting group on the farm machine, read there alone, with three values:

- a list, each entry a program name or a folder; gaming mode is on while a listed program, or any program under a listed folder, runs;
- the CPUs the farm prefers while it is on, where empty means every CPU;
- the run slots the farm offers while it is on, where empty means no change.

With an empty list nothing changes and nothing is watched.
Gaming mode ends when no listed program runs, and the farm gets its CPUs and slots back.
Runs that hold a slot when it starts finish.
The farm window says when it is on and which program caused it.

## How

- The script that turns the farm on, from `farm-explicit-start`, looks at the running programs every few seconds and sets the CPUs,
  since the distribution sees no Windows program.
  It tells lym in the distribution to change the slots, as it already hands over the tailnet status.
- The CPUs are a preference on the process `vmmemWSL`, set with `SetProcessDefaultCpuSets`, and need no restart of WSL.
- Add no detection by full screen or GPU load, no exception list, no per-program settings and no schedule.

## Check first

- That the script, run as administrator, may set the CPU preference on `vmmemWSL`, and that clearing it gives every CPU back.
  Where it may not, stop and ask the parent instead of building another way.
- Only the operator's machine Septim can show this.
  Ask the parent for it: the parent runs commands there, and a run may not.

## Measured on Septim (2026-12-25)

- Process Lasso holds `vmmemwsl` to CPUs 16-31 there with its own rule of the same kind.
  Under 32 busy loops in WSL, CPUs 16-31 ran at 98-99 % and CPUs 0-15 at 0-6 %.
- CPUs 0-15 share 96 MB of L3 cache and CPUs 16-31 share 32 MB.
- The operator removes that rule once this is in place, since it holds the farm there all the time.
