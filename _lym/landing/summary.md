# Run gate tier and build shells in a low-CPU-weight scope

A nice value orders processes only inside one cgroup.
A gate run's tier and build shells ran in the agent pane's scope at nice 10.
That scope is a sibling, under the same cpu-controlled slice, of the scopes of desktop applications such as the browser, the compositor and the key remapper.
Between sibling cgroups only `cpu.weight` divides a busy CPU, so typing lagged under gate load whatever the nice value.

## What changes

- Every transient scope `internal/proc` starts through `systemd-run` now sets `CPUWeight=1`, against the default of 100.
  That covers the scope of a tier with `memory_mb` and the test binaries `proc.RunMemoryCapped` runs.
  It also sets `OOMPolicy=continue` on every such scope, so one kill no longer stops a scope with no cap of its own.
- `proc.RunScopedVia` replaces `RunMemoryCappedVia`.
  A limit above 0 behaves as before.
  A limit of 0 starts the command in a scope of its own whose memory limit is the `memory.max` of the caller's own cgroup, or none when that is `max`.
  So a shell that leaves the pane scope stays under the pane's memory cap, `reed.pane_memory_max_mib`.
  The scope's start script checks that `memory.max` before it runs the command, as it already did for a capped tier.
- A limit of 0 starts the command in place, as before, in three cases:
  on Windows, where the user manager cannot cap a scope's memory,
  and where the command's environment names neither `DBUS_SESSION_BUS_ADDRESS` nor `XDG_RUNTIME_DIR`, the only ways `systemd-run` reaches the user manager.
- `gatecli`'s `runTiedChild` runs every tier's and the build's shell through `proc.RunScopedVia`.
  The nice value is still set on the shell's process group, so it remains the fallback where no scope starts.
- A shell with no `memory_mb` whose scope fails to start is a refusal: `gate test: <what> in <dir> did not start in a scope of its own: …`, with the way forward of running from a session that reaches the user manager.
  The build's shell gets the same refusal, which it never had before, since an uncapped build never went through a scope.
- A kill at the carried cap is not reported as a kill at the tier's `memory_mb`: `capKilled` holds only for a tier's own cap.

Agent sessions and lym daemons keep their normal weight, since only the gate's child shells move.

## Design decisions

- The carried cap is the `memory.max` of the verb's own cgroup alone.
  A limit set on a cgroup between the verb's cgroup and the slice the new scope lands in is not carried.
  In a pane, the verb's own cgroup is the pane scope, which holds the pane cap.
- The user-bus check on the command's environment keeps tests and callers that pass a stripped environment, such as one holding `PATH` only, running in place as before.
  Without the check those runs would turn into refusals.
- Only the tier and build shells move into the scope.
  The `go build` of a prebuilt `lym` and the `go list` that expands a tier's pattern keep the nice value alone, in the verb's cgroup.
- Weight 1 is used rather than `idle`, which older systemd versions reject.
  A scope whose parent does not hand down the cpu controller accepts the property and ignores it.
- The memory guard's slice-pressure check reads the limit the verb sits under.
  A tier's command in its own scope now counts there only at the cgroup levels the two cgroups share; `internal/gatecli/doc.go` states this bound.

## Tests

- `TestRunScopedVia_TheScopeHoldsALowCPUWeightAndItsMemoryLimit` in `internal/proc/memorycap_linux_test.go` runs a capped and an uncapped command and reads the scope's own cgroup files.
  It checks that the command runs outside the caller's cgroup, that `memory.max` is the cap or the caller's own, and that `cpu.weight` is 1.
- `TestUncappedTierAndBuildShellsRunInALowCPUWeightScopeThatKeepsTheSessionsCap` in `internal/gatecli/tierrun_memorycap_linux_test.go` checks the same for a real tier shell and build shell.
- Both skip where the user manager cannot cap a scope's memory, and skip the weight check where the cpu controller does not reach the scope.
- The `RunMemoryCappedVia` tests are renamed to `RunScopedVia` with no change to what they check.

## To check by hand

- On a desktop with a cpu-controlled `app.slice`, run a full gate tier from an agent pane and type in the browser meanwhile.
  Check that typing no longer lags.
- During that run, check with `systemd-cgls --user` that the tier's processes sit in a `run-*.scope` of their own, and that the scope's `memory.max` equals the pane scope's.

## Merge danger

**Door:** two-way
**Blast radius:** gate
