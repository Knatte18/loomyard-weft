# Card 18 — sshd-container

**Create:**
- `lymnet/testkit/farmstart/sshd_linux.go`
- `lymnet/testkit/farmstart/sshdinit_linux.go`
- `lymnet/testkit/farmstart/sshdskip_linux_test.go`
- `lymnet/testkit/farmstart/testmain_test.go`
- `lymnet/farmserve/sshd_integration_linux_test.go`
- `plan:lymnet/testkit/farmstart#SSHD` -> `type SSHD struct`
- `plan:lymnet/testkit/farmstart#SSHServer` -> `type SSHServer struct`
- `plan:lymnet/testkit/farmstart#StartSSHD` -> `func StartSSHD(tb testing.TB, config SSHD) *SSHServer`
- `plan:lymnet/testkit/farmstart#SSHServer.Dial` -> `func (s *SSHServer) Dial(address string) (net.Conn, error)`
- `plan:lymnet/testkit/farmstart#SSHServer.ProxyCommand` -> `func (s *SSHServer) ProxyCommand() string`
- `plan:lymnet/testkit/farmstart#sshdLacks` -> `func sshdLacks() string`
- `plan:lymnet/testkit/farmstart#TestTheSSHDTestsSkipWithAReasonTheFarmReruns` -> `func TestTheSSHDTestsSkipWithAReasonTheFarmReruns(t *testing.T)`
- `plan:lymnet/testkit/farmkit#SetupSSHD` -> `func SetupSSHD(t testing.TB, dirs peerengine.Dirs) (authorizedKeys, settings string)`
- `plan:lymnet/farmserve_test#TestAPeersLoginIsHeldToItsForcedCommandAndPorts` -> `func TestAPeersLoginIsHeldToItsForcedCommandAndPorts(t *testing.T)`

**Edit:**
- `lymnet/testkit/farmstart/role.go`
- `lymnet/testkit/farmstart/doc.go`
- `cmd/lym#bannedTokens`
- `pattern/PATTERN-test-speed.md`
- `pattern/PATTERN-gate-farm.md`

**Uses:**
- `lymnet/peerengine#SSHCommand`
- `lymnet/peerengine#authorizedKeysText`
- `lymnet/peerengine#sshdDropInText`
- `internal/gatecli#missingToolSkip`
- `internal/gatecli#missingCapabilitySkip`
- `lymnet/farmserve/doc.go`

**After:**
- `11-farm-starter`
- `16-farm-packages-move`

**Intent:** Run a real `sshd` in an unprivileged container, and hold today's SSH entry, forced command, `permitlisten` and reverse forward to it, which rest on sshd(8) and review so far.

`StartSSHD` starts the test binary in the role `sshd-init` in user, mount, PID and network namespaces of its own.
The init waits on a pipe until the starter has mapped its ids with `newuidmap` and `newgidmap`: the test user to root, and the user's subordinate range from 1 up.
It then builds the container's root and starts `/usr/sbin/sshd -D -e` there:

- the root is a tmpfs, with `/usr` bound and `/bin`, `/sbin`, `/lib` and `/lib64` linked or bound as the host has them, a fresh `/proc`, and the device nodes `sshd` needs bound;
- `/etc` holds a `passwd`, `group` and `nsswitch.conf` of its own, the host's loader cache, a host key made for the test, and a `shadow` bound in that unlocks the login user `lymfarm`;
- `/run/sshd` is a directory of mode 755;
- `lymfarm`'s home holds a root-owned `.ssh/authorized_keys`;
- `/opt/lymnet-test` holds copies of the test binary and of each file `SSHD.Files` names, a map from a name there to a host path.
  They are root-owned, and `lymfarm` may read them and execute the binary, whose own directory on the host is closed to a mapped subordinate id;
- `/var/lib/lymfarm/lym`, the path today's forced command names, is a root-owned script.
  It sets `RoleEnv` to the farm role and executes the copied test binary with its arguments and the flags `SSHD.EntryFlags` names, since sshd hands it none of the test's environment.
  Those flags name the files by their paths below `/opt/lymnet-test`, the policy file among them.

A test reaches the container's network through a unix socket in the test's own directory.
The starter listens on it and hands the init the listening descriptor, so no directory is shared.
`SSHServer.Dial` asks it to connect to an address there, and `ProxyCommand` is the test binary in the role `sshd-connect`, which joins its standard streams to such a connection.
So the test runs `peerengine.SSHCommand` unchanged but for its options, and nothing listens on the host.
Those options are the proxy command, `-F none`, a `UserKnownHostsFile` in the test's own directory, since each container has a new host key,
and for a forward `ExitOnForwardFailure=yes`, as the listener's own session sets it, so a denied forward ends the session.
The container ends with the test: its init leads a PID namespace, and cleanup kills it.

`ServeRole` gains the two role names.

`StartSSHD` first asks `sshdLacks`, which names why the container cannot run here, or nothing, and skips the test with that text before it starts anything.

- For `newuidmap`, `newgidmap` or `sshd`, looked for in that order and `sshd` in `/usr/sbin` too, it is the lookup's own error,
  such as `exec: "newuidmap": executable file not found in $PATH`.
- For a process with `no_new_privs` set, under which `newuidmap` maps nothing, it says so, and for a user with no subordinate range it names the missing range and its file.
  Inside a farm run, which `farmwire.RunEnv` tells, either text opens with `skipped inside a farm run: `.
  A farm's runner sets `no_new_privs`, so a farm run always ends here at the latest.

`missingToolSkip` of `internal/gatecli` matches the first form and `missingCapabilitySkip` the farm run's, so a farm that skipped the test has the hub's machine run it.

`sshdskip_linux_test.go` is tier0.
`TestTheSSHDTestsSkipWithAReasonTheFarmReruns` points `PATH` at an empty directory, so `newuidmap` is absent, and calls `StartSSHD` itself with a `testing.TB` that records its skip.
It wants the literal `exec: "newuidmap": executable file not found in $PATH` in the recorded reason, the form `internal/gatecli`'s counter test holds its pattern to.
It sets a process-global variable, so it is not parallel, it starts nothing, and it adds no measurable time to a tier0 run.
`testmain_test.go` is untagged support.
`bannedTokens` and the list in `PATTERN-test-speed.md` gain `farmstart.StartSSHD`, which this in-package test calls by its bare name.

`farmkit.SetupSSHD` reads the forced-command lines and the sshd settings out of the setup script `peerengine` wrote for `dirs`, so the container runs today's lines and no copy of them.

`sshd_integration_linux_test.go` is tier1 and holds one flow test over one container, with peer `alpha` approved for two hubs.
It is an external test of the package, and `StartSSHD`'s skip is the only one it has.
`TestAPeersLoginIsHeldToItsForcedCommandAndPorts` asserts:

- the entry word `port <origin>` prints the port the policy pins, so the forced command ran as `lymfarm` with the asked command in its environment;
- a login that asks for a shell command gets the entry's refusal and runs nothing;
- a session that asks for `forward` with a reverse forward of its pinned port prints the ready line,
  and a connection to that port inside the container reaches the test's listener on the host;
- the same request for a port of no approved hub ends with ssh's own failure exit, as `permitlisten` denies the forward;
- a key the record does not name is refused.

`PATTERN-gate-farm.md`'s line that sshd's own denials rest on review names this test instead, and says what it leaves to sshd(8): keepalive and the service's own start.

**ImpactSummary:** Test support and one tier1 test; no production code changes.
