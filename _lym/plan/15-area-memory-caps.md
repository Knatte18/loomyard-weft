# Card 15 — area-memory-caps

**Create:**
- `plan:internal/proc#CapScope` -> `func CapScope(pid int, unit string, limit int64, cpuWeight uint64) (cgroup string, err error)`
- `plan:internal/proc#LowCPUWeight` -> `const LowCPUWeight uint64 = 1`
- `plan:internal/areaengine#supervisor.capMemory` -> `func (s *supervisor) capMemory(peer Peer, req Request) Answer`
- `plan:internal/areaengine#supervisor.killScope` -> `func (s *supervisor) killScope(peer Peer, req Request) Answer`
- `plan:internal/areaengine#InsideCapper` -> `type InsideCapper struct`
- `plan:internal/areaengine#InsideCapper.CapMemory` -> `func (c InsideCapper) CapMemory(pid int, limit int64, kind string) (string, error)`
- `plan:internal/areaengine#InsideCapper.KillScope` -> `func (c InsideCapper) KillScope(cgroup string) error`
- `plan:internal/areaengine#Proc.CapAdmission` -> `func (p Proc) CapAdmission(pid, supervisorPID, launcherPID, serverPID int, hubKey string) error`
- `plan:internal/areaengine_test#TestCapAdmission` -> `func TestCapAdmission(t *testing.T)`
- `plan:cmd/lym#installAreaSeams` -> `func installAreaSeams()`

**Edit:**
- `plan:internal/areaengine#supervisor.handle`
- `cmd/lym#newRoot`
- `cmd/lym#TestPersistentPreRunE_InstallsSeams`
- `plan:internal/areacli_test#TestArea`

**Extends:**
- `internal/proc/doc.go`
- `internal/areaengine/doc.go`

**Uses:**
- `internal/proc#InstallAreaCapper`
- `internal/areaengine#DialInside`

**Intent:** D9's `cap-memory` and `kill-scope` verbs, and their client installed in every lym process inside an area.

`proc.CapScope` is the host-side scope maker the verb uses: `busctl` `StartTransientUnit` for `pid` with `MemoryMax=limit`, `MemorySwapMax=0`, `OOMPolicy=continue`, and `CPUWeight=cpuWeight` when it is above 0, waiting for the pid's cgroup as `capProcessMemoryPlatform` does; it answers the cgroup path.
`LowCPUWeight` is the CPU weight of a scope that yields the CPU, and proc's unexported `scopeCPUWeight`, the string `systemd-run` takes, is derived from it, so the two never drift.

`supervisor.capMemory` takes a pid, a limit and a kind, `pane` or `run`. Before anything else it opens a pidfd for the pid (`pidfd_open`), so the checks and the move name one process; then it refuses unless all hold:
the pid carries a seccomp filter (`Seccomp_filters` 1 or more);
it descends from the supervisor (the parent chain read from `/proc/<pid>/stat` reaches the supervisor's pid, the pidfd still live after the walk);
and it is either a process in the supervisor's scope other than the launcher and the tmux server (the launcher's pid it holds; the server's from its socket's `SO_PEERCRED`), or a process in a pane or run scope of the area, never one in an attach scope.
So the launcher, the server, the supervisor's host-side children (the relay among them), the operator's attach clients and their commands are refused (D9's bound).
`Proc.CapAdmission` is that judge over `p.Root`, the pidfd's liveness checked by the verb around it, so it reads a recorded proc tree in its test; each refusal names the check that failed.
It then makes `lym-area-<hub key>-<kind>-<pid>.scope` through `CapScope`, passing `proc.LowCPUWeight` for a `run` and 0 for a `pane`, records the scope in the supervisor record, and answers its cgroup path.
It sets only those properties and starts no process, so no agent gains a bus call through it.
`supervisor.killScope` takes a cgroup path and writes `1` to its `cgroup.kill` only when the record lists it as a pane or run scope, never the supervisor's scope or an attach scope.
`supervisor.handle` routes both verbs.

`InsideCapper` holds the area state directory and satisfies `proc.AreaCapper`, dialing the supervisor with `DialInside` per call.
`installAreaSeams` runs in the root pre-run, before any module's hook, and, when `areaengine.HostProc().Self()` finds the process inside an area, installs an `InsideCapper` with `proc.InstallAreaCapper`; outside an area, and under `go test` where the pre-run block is skipped, it installs nothing.
It is the one place the in-area seams are installed (card 21 adds the token file's); `TestPersistentPreRunE_InstallsSeams` gains `installAreaSeams` among the installs it pins.
So the pane cap reed makes through `proc.CapProcessMemory` and every gate tier and build through `RunScopedVia` (`gaterun.RunTiedChild`) keep their scopes inside an area.
The OOM watch reads its cgroup as today; the journal is unreadable inside, so its notice falls back to a count.

`TestCapAdmission`, tier0, under 0.1 seconds added to one `tier0` run, over recorded proc trees in a temp directory (`status`, `stat` and `cgroup` per pid): a filtered pane-scope descendant of the supervisor is admitted; a pid with no filter, one outside the supervisor's tree, the launcher, the server, a host-side child of the supervisor in no area scope, and a process in an attach scope are each refused naming the failed check.

`TestArea` gains subtests (D9): a strand pane launched in the area lands in its pane scope with its `MemoryMax`;
a `RunMemoryCapped` child's own children land in the run scope, and after a kill of its command `kill-scope` leaves none of them alive;
`cap-memory` refuses a pid outside the supervisor's tree, the relay's pid (once card 23 adds it), the tmux server's pid and the launcher's pid, and `kill-scope` refuses the supervisor's scope;
a `lym gate test` tier with a memory limit run from a pane runs its test process tree in a run scope of the area with that `MemoryMax`.
The attach-scope refusals join when card 16 adds the attach client.

**ImpactSummary:** Adds two supervisor verbs, a proc scope maker and a root pre-run installer that acts only inside an area; host processes are unchanged.
