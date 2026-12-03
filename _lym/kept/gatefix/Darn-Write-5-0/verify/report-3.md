The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-language-seam/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/internal/farmserve.TestReceiveDependencies/AnOwnerExecutableFileIsInstalledExecutableForEveryUser:
internal/farmserve/dependencies_test.go:141: mode of tool.pkg/1.0.0/tools/run = &{run 9 448 {759024639 63931895757 0xd19d40} {84 7934810 1 33216 999 987 0 0 9 4096 8 {1796298957 759024639} {1796298957 759024639} {1796298957 759024639} [0 0 0]}}, <nil>; want 755

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerNamespacesAndMounts:
internal/farmserve/namespace_integration_linux_test.go:76: disk = "writable" (found true); want "read-only"
init=/srv/lf/je2n/tmp/lym-999/rtiyb/f3518334440/lymfarm run -mask /srv/lf/je2n/tmp/lym-999/r4c4e/TestRunnerNamespacesAndMounts4070911898/001 -read-only /srv/lf/je2n/tmp/lym-999/r4c4e/TestRunnerNamespacesAndMounts4070911898/002 -stand-ins -toolchain-parent /srv/lf/je2n/tmp/lym-999/rtiyb/k40569375...
links=1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000\    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00|
masked=
mask=writable
read-only=refused
disk=writable
root=ro,relatime,discard,errors=remount-ro,data=ordered
tree=writable
internal/farmserve/farmkit.go:270: farm server stderr:

github.com/Knatte18/loomyard/internal/farmserve.TestRunnerMode/TheResultCarriesWhatTheAttemptFound/TheProcessCap:
internal/farmserve/runner_integration_linux_test.go:474: runner: exit status 1

github.com/Knatte18/loomyard/internal/gatecli.TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere:
internal/gatecli/farmmodules_integration_linux_test.go:165: the run went to "septim"; want this machine; the gate call printed:
gate test: tier0 runs on this machine, not the farm: the farm lacks dependencies this machine cannot send it: farmlisten: run `go mod download example.com/one@v1.0.0 example.com/ghost@v1.0.0`: exit status 1: go: example.com/ghost@v1.0.0: reading file:///srv/lf/je2n/tmp/lym-999/r4c4e/TestFarmRunG...
go: downloading example.com/two v1.0.0
gate test: tier0 computed wait 0.0s discovered 1 passed 1 failed 0 skipped 0 wall 0.2s exit 0 log /srv/lf/je2n/tmp/lym-999/rotd0/f-1427093935/container/warp-bare-LYMHUB/_bolt/.lym/gate/runs/20261203T115609Z-tier0-12301.log
gate test: started 1 test binaries in tier0

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
