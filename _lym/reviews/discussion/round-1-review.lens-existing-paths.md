```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens review of the closed-area discussion record.

**Paths traced, per decision**

- D3, server environment against `proc`'s user-bus check (`userBusEnvPrefixes` = `DBUS_SESSION_BUS_ADDRESS=`, `XDG_RUNTIME_DIR=`): **breaks**. D3 removes only the first, so in-area `RunScopedVia` with limit 0 still runs its `scopeStarts` probe, a `systemd-run` spawn the area refuses. It falls back to starting in place, so this costs a spawn per call and no correctness. It is folded into finding 1.
- D9, `proc.CapProcessMemory` from the reed pane launch (`panememory.go`): survives, since D9 routes it to `cap-memory`.
- D9, `proc.RunMemoryCapped` from `testcover/runner.go`: survives, since D9 routes it.
- D9, `proc.RunScopedVia` from `gaterun.RunTiedChild`, called by `gaterun/command.go:107` with `command.MemoryLimit` (the tier's `MemoryMB << 20`, `gatecli/tierrun.go:641`, `gateslot/tiers.go:65`) and by `gatecli/build.go:55` with limit 0: **breaks** (finding 1).
- D9, `probeMemoryScope` (`sync.OnceValue`, a real `systemd-run` probe): **breaks** silently. Inside the area it gets `EACCES` on the bus, so `starter` is `""` and every capped run takes `runDataLimited` (finding 1).
- D9, OOM watch reading `memory.events` and the journal: survives (D9 states the count fallback).
- D12, `slackengine.EnsureRelay`, `EnsureRelayWhileAway` (dobby's tick), `StopRelay` (`runproc.EndRole` under `HubOwner`), `SpawnRelayFromIntermediate` (double fork): survives. D12 routes start, the away variant and every end through the verb, and the supervisor's subreaper adopts the relay.
- D13, `hibernatecli/spawn.go`'s `systemctl hibernate`: survives (the `hibernate` verb).
- D13, `kwinplace.Spawn` and `SpawnWatch`, which register under the hub's `RunProcDir` with `cmd.Dir = hubPath`: survives, since D13 replaces them with `lym area place-window` and records in the area state directory.
- D13, `battenshed` `pullAndDeploy` running `settings.Deploy` from hub landing config in the prime: survives (D13 replaces it with a recorded pending deploy).
- D7, `cmd/lym/exitsweep.go` `exitSweepBounds`, which resolves the anchor and loads `loggerconfig` from hub layers: survives (D7 names the exit hook).
- D8, `hubgeom.CreelGeometry` and `creelengine.SocketName` (socket directly in the temp root): survives (D8 moves both).
- D8, `lymtemp` `Root.Sweep` against the new `creel/` directory: survives, since Sweep never touches an unprefixed entry.
- D8, `peerPID` (`SO_PEERCRED`): survives (extended with `SO_PEERPIDFD`).
- D8, `hubregistry.Lookup` (reads the Bolt shortname) and `RepositoryName` (reads the prime's origin): survives, since D8 has both read the area-registry entry for an area hub.
- D6, machine-record readers and writers at the old `hubs.json`: survives (D6's move and outside-only fallback).
- D3, `reedengine` `stripTraceID`, `stripIdentityEnv` and the scrub at the server spawn: survives (D3 reuses them).

**Findings**

1. **MEDIUM**, class `design`, location: decision-record D9 (lines 323–338) and D3 (lines 100–102).
   Summary: D9 reroutes `CapProcessMemory` and `RunMemoryCapped` but not `proc.RunScopedVia`, the path every in-area `lym gate test` tier and build runs through. Inside the area, `probeMemoryScope`'s `systemd-run` probe fails on the refused bus, so `starter` is `""`. A tier with `MemoryMB` set then falls back to the per-process `RLIMIT_DATA` limit (`runDataLimited`) instead of a scope capping the tree, and loses the low-CPU-weight scope. The record states no rule for this path and no criterion covers it.
   Evidence:
   - `internal/proc/memorycap_linux.go`: lines 172–189 (`runScopedPlatform`), 260–263 (`runMemoryCapped` falls back to `runDataLimited` when `starter` is `""`), 61–62 (`userBusEnvPrefixes`).
   - `internal/gaterun/child.go`: line 93.
   - `internal/gaterun/command.go`: line 107.
   - `internal/gatecli/tierrun.go`: line 641.
   - `internal/gateslot/tiers.go`: line 65.
   - `internal/gatecli/build.go`: line 55.
   Fix: have D9 decide `RunScopedVia` inside an area, either through `cap-memory` with kind `run` or as a stated degradation. Add a D9 criterion for a gate tier's memory cap in an area, and have D3 also clear `XDG_RUNTIME_DIR`, or have D9 skip the in-area probe.

**Tool calls**

- grep for `systemd-run`, `busctl`, `systemctl`, `DBUS_SESSION_BUS_ADDRESS` and `XDG_RUNTIME_DIR` users, `RunTiedChild` callers and the gate `MemoryLimit`: the manifest had `RunScopedVia`'s definition but not its gate callers or the other bus users.
- grep of `hibernatecli/spawn.go` and `hibernateengine/verbs.go`, and of `gateslot` `Tier.MemoryLimit`: to confirm the hibernate host exit and whether gate tiers pass a non-zero limit.
