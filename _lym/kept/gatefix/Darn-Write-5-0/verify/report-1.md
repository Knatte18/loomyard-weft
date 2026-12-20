The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-gate-drops-update-files/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: vet tier0 (exit 1); the exit code is vet tier0's

Log tail:

time=2026-12-20T09:55:49.155+01:00 level=INFO msg="gate test: go build of lym ended" trace=3818383847e7371d error=<nil>
time=2026-12-20T09:55:49.158+01:00 level=INFO msg="gate test: spawning tier command" trace=3818383847e7371d tier=tier1
time=2026-12-20T09:55:49.223+01:00 level=INFO msg="gate test: tier command ended" trace=3818383847e7371d tier=tier1 exit=0 error=<nil>
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt/APrebuildBuildsLymWithTheRunsOwnSettings (15.90s)
--- PASS: TestTheCommandsModeRunsTheGatesOwnAttempt (0.00s)
PASS
lym test cost: {"processes":38,"git_calls":30,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":308872629,"write_bytes":142153148,"read_calls":75129,"write_calls":11096,"minor_faults":314680,"major_faults":1,"voluntary_switches":33675,"involuntary_switches":46282},"user_seconds":30.956564999999998,"system_seconds":1.65303}
ok  	github.com/Knatte18/loomyard/internal/farmlive	16.009s
gate test: tier5 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier5 computed host farm:septim wait 2.2s discovered 37 passed 36 failed 0 skipped 1 wall 64.7s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T085549Z-tier5-1349667.log
gate test: started 1 test binaries in tier5
# github.com/Knatte18/loomyard/internal/orchcli [github.com/Knatte18/loomyard/internal/boardengine.test]
github.com/Knatte18/loomyard/internal/tenting/sockets.go:49:6: internal compiler error: panic: assertion failed

Please file a bug report including a short program that triggers the error.
https://go.dev/issue/new
gate test: tier0 builds with GOFLAGS="-trimpath -p=16", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier0 vet host farm:septim wait 3.6s discovered 0 passed 0 failed 0 skipped 0 wall 36.2s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T085629Z-tier0-1349667.log
gate test: started 0 test binaries in vet tier0
gate test: --stop-on-fail ended the call after vet tier0 failed, so guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base b7aff5e504ea201625df231fa97e490f65a3c83a`
gate test: failure report, every failure of this call:
vet tier0 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T085629Z-tier0-1349667.log:
  its output:
    # github.com/Knatte18/loomyard/internal/orchcli [github.com/Knatte18/loomyard/internal/boardengine.test]
    github.com/Knatte18/loomyard/internal/tenting/sockets.go:49:6: internal compiler error: panic: assertion failed
    Please file a bug report including a short program that triggers the error.
    https://go.dev/issue/new
gate test: the change touches cmd/lym/farmjob.go, internal/gatecli/farmattempt.go, internal/gatecli/farmattempt_integration_linux_test.go, internal/gatecli/farmdoc.go, internal/gatecli/farmresults.go, internal/gatecli/farmresults_test.go, internal/gatecli/farmrun_integration_linux_test.go, internal/...
gate test: failed runs: vet tier0 (exit 1); the exit code is vet tier0's
gate test: farm skips: the farm skipped 14 tests for a missing program or host capability, and 1 of them did not run on this machine either, so this call's verdict does not cover them; way forward: take the step the lines above name
gate test: the change adds or edits tier1 tests in internal/gatecli that this call does not run: TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmWorktreeFlowsOnOneLiveFarm; way forward: lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm)$'
