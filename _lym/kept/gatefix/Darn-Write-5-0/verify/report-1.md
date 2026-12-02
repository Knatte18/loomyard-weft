The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-update-no-gap/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/ACommandGetsTheRunsEnvironmentOverTheSentOne:
internal/farmserve/runner_integration_linux_test.go:208: runner: exit status 1
XDG_CACHE_HOME=/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeACommandGetsTheRunsEnvironmentOverTheSentOne1976592023/001/ab12/home/.cache
HOME=/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeACommandGetsTheRunsEnvironmentOverTheSentOne1976592023/001/ab12/home
GOTOOLCHAIN=local
XDG_STATE_HOME=/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeACommandGetsTheRunsEnvironmentOverTheSentOne1976592023/001/ab12/home/.local/state
GOFLAGS=-count=1 -trimpath -mod=readonly
TMPDIR=/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeACommandGetsTheRunsEnvironmentOverTheSentOne1976592023/001/ab12/tmp/lym-999/r70b9
LYM_GATE_CHILD_8_1=1

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/TheInitReapsAnOrphanOfTheCommand:
time=2026-12-02T20:15:44.266+01:00 level=INFO msg="farmserve: started the run's commands" trace=717580c48e477329 dir=/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeACommandGetsTheRunsEnvironmentOverTheSentOne1976592023/001/ab12 pid=8
time=2026-12-02T20:15:44.277+01:00 level=INFO msg="gate test: spawning tier command" trace=12aa86e03f07111c tier=tier1
internal/farmserve/runner_integration_linux_test.go:523: runner: exit status 1
orphan=reaped

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/ClosedInputEndsTheCommandsAndWritesNoResult:
internal/farmserve/runner_integration_linux_test.go:505: runner = exit status 1, result ""; want exit 0 and no result

github.com/Knatte18/loomyard/internal/farmserve.TestServerLogsToItsRAMRoot:
internal/farmserve/ramroot_integration_linux_test.go:162: Run() = false, <nil>; want a result
time=2026-12-02T20:15:44.355+01:00 level=INFO msg="gate test: spawning go build of lym" trace=e0335d18965994db tier=tier1
internal/farmserve/farmkit.go:246: farm server stderr:
time=2026-12-02T20:15:44.239+01:00 level=INFO msg="farmserve: started the namespace probe" trace=60746d4d2865bda6 pid=2423
time=2026-12-02T20:15:44.243+01:00 level=INFO msg="farmserve: the namespace probe ended" trace=60746d4d2865bda6 pid=2423 err=<nil>

github.com/Knatte18/loomyard/internal/farmserve.TestProvisionSendsTheCallersGoAndTheNextRunUsesIt:
internal/farmserve/provision_integration_linux_test.go:68: Run() = {Started:false ExitCode:0 GuardKills:[] ProcessCap: MemoryCap: TimedOut:false StrayFiles: LowFreeSpace:false Refusal: UnpackSeconds:0 PrebuildSeconds:0 CommandSeconds:0}, false, <nil>; want a run that exits 0
internal/farmserve/farmkit.go:246: farm server stderr:

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/TwoRunsUnderOneRAMRootShareTheBuildCache:
internal/farmserve/runner_integration_linux_test.go:383: runner: exit status 1
WORK=/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeTwoRunsUnderOneRAMRootShareTheBuildCache2040484195/001/ab12/tmp/lym-999/rfla4/go-build970188516
mkdir -p $WORK/b001/
echo '# import config' > $WORK/b001/importcfg # internal
cd /srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeTwoRunsUnderOneRAMRootShareTheBuildCache2040484195/001/ab12/tree
/var/lib/lymfarm-go/go1.26.8/pkg/tool/linux_amd64/compile -o $WORK/b001/_pkg_.a -trimpath "/srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeTwoRunsUnderOneRAMRootShareTheBuildCache2040484195/001/ab12/tree=>farmrun.test;$WORK/b001=>" -p farmrun.test -lang=go1.22 -complete -buildid A5qOY1vgQD3lbpMVC_5...
go tool buildid -w $WORK/b001/_pkg_.a # internal
cp $WORK/b001/_pkg_.a /srv/lf/juds/tmp/lym-999/rcixm/TestRunnerModeTwoRunsUnderOneRAMRootShareTheBuildCache2040484195/001/gocache/8a/8aaa21ea0e60d95916ef7570f54f590adfe3aaf70648c43c569e084a5deb0692-d # internal

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerNamespacesAndMounts:
internal/farmserve/namespace_integration_linux_test.go:56: Run() = false, <nil>; want a result
init=/srv/lf/juds/tmp/lym-999/r2yai/f3943254729/lymfarm run -mask /srv/lf/juds/tmp/lym-999/rcixm/TestRunnerNamespacesAndMounts3026630858/001 -read-only /srv/lf/juds/tmp/lym-999/rcixm/TestRunnerNamespacesAndMounts3026630858/002 -stand-ins -go-dir /srv/lf/juds/tmp/lym-999/r2yai/k4162578416/go /srv...
links=1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000\    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00|
masked=
mask=writable
read-only=refused
disk=writable
root=ro,relatime,discard,errors=remount-ro,data=ordered

github.com/Knatte18/loomyard/internal/farmserve.TestServerTrimsItsCachesBeforeAGrantOverTheirBound:
internal/farmserve/ramroot_integration_linux_test.go:279: first run: the run gave no passing result
internal/farmserve/farmkit.go:246: farm server stderr:

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ShortFreeSpaceDuringTheRunIsFlagged:
internal/farmserve/runsession_integration_linux_test.go:413: run = {result:{Started:false ExitCode:0 GuardKills:[] ProcessCap: MemoryCap: TimedOut:false StrayFiles: LowFreeSpace:false Refusal: UnpackSeconds:0.009989596 PrebuildSeconds:0 CommandSeconds:0} ok:false}; want exit 0 with the low-free-...

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/APassingCommandGivesItsResult:
lymfarm: farmserve: the run's commands ended on killed
lymfarm: farmserve: the run's commands ended on killed
internal/farmserve/runsession_integration_linux_test.go:413: run = {result:{Started:false ExitCode:0 GuardKills:[] ProcessCap: MemoryCap: TimedOut:false StrayFiles: LowFreeSpace:false Refusal: UnpackSeconds:0.005439049 PrebuildSeconds:0 CommandSeconds:0} ok:false}; want exit 0 with the low-free-...

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers:
internal/farmserve/runsession_integration_linux_test.go:464: Run() = {Started:false ExitCode:0 GuardKills:[] ProcessCap: MemoryCap: TimedOut:false StrayFiles: LowFreeSpace:false Refusal: UnpackSeconds:0 PrebuildSeconds:0 CommandSeconds:0}, false, <nil>; want a result of a command that ran and ex...
internal/farmserve/farmkit.go:246: farm server stderr:
time=2026-12-02T20:15:44.456+01:00 level=WARN msg="farmserve: a runner's own user namespace was refused, so its namespaces sit in the server's" trace=c72eae3aa8200adf err="fork/exec /srv/lf/juds/tmp/lym-999/r2yai/f2595489954/lymfarm: no space left on device"

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/TheFilterAndTheCoreLimitBoundEveryCommand:
internal/farmserve/runner_integration_linux_test.go:290: runner: exit status 1
ulimit=0
core=1 1
vsock=refused
io_uring_setup=refused
prlimit64-with-old=refused
prlimit64-skip=allowed
prlimit64-read=allowed

github.com/Knatte18/loomyard/internal/farmserve.TestUpdate/AServerStartedAsThePreviousBinaryPutsTheUpdateAtTheInstalledPathAndServesTheNextRun:
lymfarm: farmserve: the run's commands ended on killed
internal/farmserve/update_integration_linux_test.go:344: Run() = {ok:false err:<nil>}; want a result
internal/farmserve/update_integration_linux_test.go:86: farm server stderr:

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/TheResultCarriesWhatTheAttemptFound/AStrayFile:
lymfarm: farmserve: the run's commands ended on killed
internal/farmserve/runner_integration_linux_test.go:473: runner: exit status 1

github.com/Knatte18/loomyard/internal/farmserve.TestRunSession/AnOversizedResultEndsTheRunWithNoResult:
internal/farmserve/runsession_integration_linux_test.go:323: state = {PID:1601 Address:127.0.0.1:45625 TokenSHA256:72cd6e8422c407fb6d098690f1130b7ded7ec2f7f5e1d30bd9d521f015363793 BindCause: Farms:[{Machine:septim BuildID:f33954e86baf74368d2b7687c90b0f3f21f26509058a925024313c9ad2ab5ec2 Protocol:...
internal/farmserve/farmkit.go:246: farm server stderr:

More failures are in the full log.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
