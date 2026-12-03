# Card 9 — proc-area-scopes

**Create:**
- `plan:internal/proc#StartScope` -> `func StartScope(pid int, unit string) (cgroup string, err error)`
- `plan:internal/proc#StopScope` -> `func StopScope(unit string) error`
- `plan:internal/proc#UnitsWithPrefix` -> `func UnitsWithPrefix(prefix string) ([]string, error)`
- `plan:internal/proc#AreaCapper` -> `type AreaCapper interface`
- `plan:internal/proc#InstallAreaCapper` -> `func InstallAreaCapper(capper AreaCapper)`
- `plan:internal/proc#runAreaCapped` -> `func runAreaCapped(capper AreaCapper, cmd *exec.Cmd, limit int64, kind string, start StartFunc) (killed, treeKilled bool, err error)`
- `plan:internal/proc_test#TestAreaCapper` -> `func TestAreaCapper(t *testing.T)`

**Edit:**
- `internal/proc#capProcessMemoryPlatform`
- `internal/proc#runMemoryCappedPlatform`
- `internal/proc#runScopedPlatform`

**Extends:**
- `internal/proc/doc.go`

**Uses:**
- `internal/proc#ErrNoUserBus`
- `internal/proc#killScope`

**Intent:** The bus operations the supervisor and `lym area start` and `stop` need, and D9's routing of the memory caps through the supervisor inside an area.

Host side, over `busctl --user` as `capProcessMemoryPlatform` already reaches the user manager:
`StartScope` moves `pid` into a transient scope `unit` with no memory property and answers its cgroup (the supervisor's scope and an attach scope, D3, D6);
`StopScope` stops a unit; `UnitsWithPrefix` lists the loaded units whose names open with `prefix` (`ListUnitsByPatterns`), for `lym area stop` (card 13).
Each fails wrapping `ErrNoUserBus` on a host with no user bus. The Windows files refuse with `errors.ErrUnsupported`.

Inside an area (D9): `AreaCapper` is the seam, with methods `CapMemory(pid int, limit int64, kind string) (cgroup string, err error)` and `KillScope(cgroup string) error`;
`areaengine`'s client satisfies it (card 15), and `cmd/lym` installs it with `InstallAreaCapper` only in a process that finds itself inside an area, since `areaengine` imports `proc` and `proc` cannot import it.
With a capper installed:
- `CapProcessMemory` (through `capProcessMemoryPlatform`) asks `CapMemory(pid, limit, "pane")` and ignores the unit name, the supervisor naming the scope `lym-area-<hub key>-pane-<pid>.scope`; no `busctl` runs, and `namesUserBus` is never probed.
- `RunMemoryCapped` and `RunScopedVia` (through `runMemoryCappedPlatform` and `runScopedPlatform`) go to `runAreaCapped`, with kind `run`.
  It starts a held child, `/bin/sh -c` a script that reads one byte from an inherited pipe and then `exec`s the command, asks `CapMemory` for that pid, and only then writes the byte, so no child of the command starts outside the scope.
  A `RunScopedVia` limit of 0 passes the caller's own `memory.max` as `ownMemoryLimits` reads it today, so a run from a pane stays under the pane's cap; the supervisor sets the run scope's low CPU weight.
  A refused cap falls back to `runDataLimited`'s `RLIMIT_DATA` as today, releasing the held child after setting the limit.
  After a kill of its command `runAreaCapped` asks `KillScope` with the answered cgroup, in place of `killScope`'s own `cgroup.kill` write, and reads `memory.events` from that cgroup as today for `treeKilled`.
  It sets `killed` as `runMemoryCapped` sets it, so `RunMemoryCapped` inside an area still reports a command the kernel ended with SIGKILL;
  `runScopedPlatform` discards `killed`, as its return carries none.
Without a capper every path is unchanged, so a host with no area and every Windows build behave as before.
The three `Edit` glyphs name the Linux declarations (`processscope_linux.go`, `memorycap_linux.go`); their Windows twins in `processscope_windows.go` and `memorycap_windows.go` stay as they are, so the area branch is Linux-only.
Bound: the capper can only ask the supervisor, which checks every pid it is asked about (card 15); `proc` gains no new way to leave a scope.

`TestAreaCapper`, tier1, not parallel since it installs the process-global capper and removes it in cleanup:
a recording capper that answers the child's own cgroup from `/proc/<pid>/cgroup` writes a marker file inside its `CapMemory` call, and the command is `test -e <marker>`, so the run fails when the release comes before the cap and the command runs before the marker exists (the release follows the cap);
`RunMemoryCapped` of a command that kills itself with SIGKILL reports `killed` and makes the capper see `KillScope` with the cgroup it answered;
`CapProcessMemory` with the capper installed answers the capper's cgroup and runs no `busctl` (an empty `PATH` in the test's own environment would fail any lookup).
The real supervisor verbs and the scopes they make are asserted by the tier2 flow test (card 15).

**ImpactSummary:** Three platform functions gain an area branch taken only with an installed capper, which no production code installs until card 15; callers (`gaterun.RunTiedChild`, `testcover`, reed's pane cap) are unchanged.
