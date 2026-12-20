The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/machine-start-farm-on-non-farm/.lym/verify/verify-1.log

Log tail:

=== RUN   TestRestoreBytes_MeasuresAConfinedRestore/AnotherHomeStillWithholdsTheAccountsCredentials
=== PAUSE TestRestoreBytes_MeasuresAConfinedRestore/AnotherHomeStillWithholdsTheAccountsCredentials
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/AModuleWithNoDependenciesSendsNothing
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/AnotherHomeStillWithholdsTheAccountsCredentials
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/TheStageConnectsToNoOtherPort
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/TheStageConnectsToItsOwnPort
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/ARowWithoutARestoreIsRefused
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/TheStageReadsBesideAWithheldPath
=== CONT  TestRestoreBytes_MeasuresAConfinedRestore/TheStageReadsNoWithheldPath
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/TheStageConnectsToItsOwnPort (0.03s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/TheStageConnectsToNoOtherPort (0.04s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/TheStageReadsNoWithheldPath (0.05s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/ARowWithoutARestoreIsRefused (0.05s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/TheStageReadsBesideAWithheldPath (0.06s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/AModuleWithNoDependenciesSendsNothing (0.08s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore/AnotherHomeStillWithholdsTheAccountsCredentials (0.08s)
--- PASS: TestRestoreBytes_MeasuresAConfinedRestore (0.00s)
PASS
lym test cost: {"processes":7,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":203788,"write_bytes":5741,"read_calls":422,"write_calls":79,"minor_faults":33888,"major_faults":1,"voluntary_switches":2712,"involuntary_switches":874},"user_seconds":0.229285,"system_seconds":0.123668}
ok  	github.com/Knatte18/loomyard/internal/machinecli	0.129s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 3.9s discovered 107 passed 107 failed 0 skipped 0 wall 101.0s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T094737Z-tier1-2085396.log
gate test: started 1 test binaries in tier1
gate test: tier5 waits for a listed peer that can take it: the farm on septim takes no run of this hub: the farm runs lym build eb5f9c9c4c5c and this hub's is build 2ec0afd9e444, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it
{"error":"gate test: the call's host is farm, and no listed peer can take tier5: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build eb5f9c9c4c5c and this hub's is build 2ec0afd9e444, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
gate test: farm skips: the farm skipped 1 test for a missing program or host capability, and every one of them ran on this machine
