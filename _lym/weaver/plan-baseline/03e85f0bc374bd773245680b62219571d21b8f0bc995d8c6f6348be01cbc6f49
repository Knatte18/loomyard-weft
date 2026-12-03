# Card 8 — host-processes

**Create:**
- `plan:internal/areaengine#LymMainPackage` -> `const LymMainPackage = "github.com/Knatte18/loomyard/cmd/lym"`
- `plan:internal/areaengine#IsLymBinary` -> `func IsLymBinary(path string) bool`
- `plan:internal/areaengine#Proc.HostProcesses` -> `func (p Proc) HostProcesses(hubRoot, hubKey string, spare []int, isLym func(exe string) bool) ([]int, error)`
- `plan:internal/areaengine#Proc.LockHolder` -> `func (p Proc) LockHolder(dev, ino uint64) (int, bool, error)`
- `plan:internal/areaengine#HostTmuxServer` -> `func HostTmuxServer(socketPath string) (int, bool, error)`
- `plan:internal/areaengine_test#TestHostProcesses` -> `func TestHostProcesses(t *testing.T)`
- `plan:internal/areaengine_test#TestIsLymBinary` -> `func TestIsLymBinary(t *testing.T)`

**Extends:**
- `internal/areaengine/doc.go`

**Uses:**
- `internal/areaengine#Proc.ScopeHoldsProcess`
- `internal/areaengine#IsScopeOf`

**Intent:** Find a hub's host-side processes outside its area's scopes, as D3's start refusal and `lym area stop` both need, from facts the kernel reports and no record can forge.

`IsLymBinary` opens the binary at `path` and reports whether its Go build info (`debug/buildinfo.ReadFile`) names the main package `LymMainPackage`, the test `tools/deploy` makes with `lymMainPackage`.
`HostProcesses` scans `p.Root`: each pid other than those in `spare` (the caller and its ancestors, as the caller passes them),
whose canonical `cwd` link lies on or under `hubRoot` by whole path elements,
whose cgroup is no scope of the area of `hubKey`,
and for which `isLym` of `/proc/<pid>/exe` holds.
Opening `/proc/<pid>/exe` reaches the running binary whatever path it ran from and whether or not that path still holds it (proc_pid_exe(5)), so a dobby a deploy replaced by rename, one started from a worktree build, and the reed watchdog (cwd at the hub, no `runproc` record) are all found.
A process that ends during the scan is skipped. Production passes `IsLymBinary` as `isLym`; a test passes its own judge over a recorded proc tree.
`LockHolder` reads `/proc/locks` under `p.Root` for a `FLOCK` `WRITE` lock on the device and inode it is told and answers its pid; the creel daemon holds `daemon.lock` with `lock.TryAcquireWriteLock`.
It takes the device and inode, never a path, because `daemon.lock` lies under the hub root, which agents write:
its callers (cards 12 and 13) open the lock file with `OpenBeneath` under the hub root and `fstat` that descriptor, so a link planted at the lock's path, to another hub's `daemon.lock` say, fails the open and names no other hub's daemon (D3).
`HostTmuxServer` connects to a host tmux socket and answers its server's pid from `SO_PEERCRED`, and false when nothing listens or the socket is absent.

Tests:
`TestHostProcesses`, tier0, under 0.3 seconds added to one `tier0` run, over a proc tree built in a temp directory (per-pid `cwd` and `exe` links, `cgroup` files, a `locks` file):
a pid with cwd under the hub and a judged-lym exe is found; one with cwd outside the hub, one whose exe the judge refuses, one in an area pane scope of the hub, and a spared pid are not; `LockHolder` answers the pid holding the recorded device and inode and false for another inode.
`TestIsLymBinary`, tier1: a binary `lymbin.Build` makes is lym, and the running test binary is not.

**ImpactSummary:** New readers over /proc in areaengine with no caller until cards 12 and 13.
