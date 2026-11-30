# Run gate test and build shells in low-CPU-weight scopes

On Linux, `lym gate test` now starts each tier shell and the build shell in a transient systemd user scope with `CPUWeight=1`, against the default of 100.
This is meant to stop typing in desktop applications from lagging while tests run.

The existing nice value cannot do that on its own.
It orders processes only inside one cgroup, while sibling cgroups share a busy CPU by `cpu.weight`.
The nice value stays, and is all that applies where the shell runs without a scope.
Agent sessions and daemons keep their normal weight.

## Memory caps

- A tier with `gate.tiers.<tier>.memory_mb` keeps that cap with no swap, and its scope now has the low weight too.
- A tier without `memory_mb`, and the build, would otherwise leave the memory cap of the session that runs the verb (`reed.pane_memory_max_mib` for an agent pane).
  Their scope therefore copies the `memory.max` and `memory.swap.max` of the verb's own cgroup.
- A kernel kill at that copied cap prints a line naming the session's cap and the way forward.
  It fails a tier, which is not rerun.
  For the build, the exit code alone still decides.

## Design points

- `proc.RunMemoryCappedVia` is now `proc.RunScopedVia`, and accepts a limit of 0 for "no cap of its own".
  `proc.RunMemoryCapped` does not set the low weight.
- A shell with no cap of its own runs in place, as before, when the user manager cannot cap a scope's memory,
  or when its environment names neither `DBUS_SESSION_BUS_ADDRESS` nor `XDG_RUNTIME_DIR`.
- When the verb's cgroup sets no `memory.max`, a throwaway scope is started first, and the shell runs in place if that fails.
- When there is a cap to keep and the scope cannot start, the run is refused rather than run uncapped.
- The copied cap is a separate limit of the same size, not a shared budget:
  the session and the shell's scope can each hold up to it.
- The limits are read from the verb's own cgroup only.
  A limit set only on an enclosing cgroup is not copied to the scope.
- The memory guard's limit for the verb now sees a scoped command's memory only at the cgroup levels both share,
  and this now applies to tiers without `memory_mb` as well.
- The `go build` of a prebuilt `lym` and the `go list` runs stay in the verb's cgroup.
- Windows behaves as before.

`reedengine.PaneMemoryMaxKey` now declares the `pane_memory_max_mib` key name, so the kill message can name it.

## To check by hand

- Type in Chrome on the Linux desktop while a heavy `lym gate test` run is going, and confirm the lag is gone.
  The new tests cover where the shell runs and what its scope holds, not how the desktop responds.
- Confirm on that host that a running tier's scope has a `cpu.weight` file reading 1.
  Where the user manager does not hand the cpu controller to its scopes, the weight has no effect and the tests of it skip.

## Merge danger

**Door:** two-way
**Blast radius:** proc
