The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-shared-build-tier/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmwire.TestDecodePairing/FieldNames:
internal/farmwire/pairing_test.go:213: TierCommand JSON field names = ["line" "dir" "env,omitempty"]; want ["line" "dir"]

github.com/Knatte18/loomyard/internal/gatecli.TestFarmRunRequest:
internal/gatecli/farmattempt_test.go:110: farmRunRequest(with a build) = commands [{Line:dotnet build All.sln Dir:/farm/tree/sln Env:[OUT=/farm/tree/out]} {Line:go test './a' Dir:/farm/tree/sub Env:[]}], rendered ["dotnet build All.sln" "go test './a'"], timeout 300 s, reason ""; want [{Line:dot...

github.com/Knatte18/loomyard/internal/gatecli.TestFarmListenerLifeCycle:
internal/gatecli/farmrun_integration_linux_test.go:388: shared build: gate test = exit 0, <nil>, gate test: cannot start the farm listener, so the tiers run on this machine: the listener, pid 28559, exited before it recorded itself; its output is in /srv/lf/0uuk/tmp/lym-999/rvqb5/f-2118543874/co...
gate test: tier5 runs on this machine, not the farm: no farm listener is running
gate test: build before tier5 wall 0.0s exit 0 log /srv/lf/0uuk/tmp/lym-999/rvqb5/f-2118543874/container/warp-bare-LYMHUB/_bolt/.lym/gate/runs/20261204T085712Z-build-28527.log
gate test: tier5 builds with GOFLAGS="-count=1 -trimpath -p=16 -timeout=20m -parallel=12 -mod=readonly", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier5 computed host local wait 0.0s discovered 0 passed 0 failed 0 skipped 0 wall 0.0s exit 0 log /srv/lf/0uuk/tmp/lym-999/rvqb5/f-2118543874/container/warp-bare-LYMHUB/_bolt/.lym/gate/runs/20261204T085713Z-tier5-28527.log
gate test: started 0 test binaries in tier5
; want a local pass with no try of the farm
internal/gatecli/farmrun_integration_linux_test.go:224: farm server stderr:
internal/gatecli/farmrun_integration_linux_test.go:224: farm server stderr:
internal/gatecli/farmrun_integration_linux_test.go:224: farm server stderr:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
