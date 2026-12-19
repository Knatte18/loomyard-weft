The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/verify/verify-22.log

Log tail:

--- PASS: TestInteractiveSpawn_NoHeadlessClaude (2.11s)
=== RUN   TestRegistration_AllModulesRegistered/discovered_non_empty
--- PASS: TestRegistration_AllModulesRegistered/discovered_non_empty (0.00s)
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServerLiteral
--- PASS: TestRegistration_AllModulesRegistered (2.11s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServerLiteral (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne (1.23s)
--- PASS: TestShuttleStop_RemoveStrandOnlyInAllowedPackages/module_tree (1.23s)
--- PASS: TestAgentMessaging_NoEngineTool/Tree (0.89s)
--- PASS: TestShuttleStop_RemoveStrandOnlyInAllowedPackages (0.00s)
--- PASS: TestAgentMessaging_NoEngineTool (0.00s)
--- PASS: TestSpawnObservability_ProductionSpawnsAreLogged (2.12s)
--- PASS: TestTierTags_OneTierPerTestFile (2.32s)
--- PASS: TestNoCgo_NoFileOfTheModuleImportsC (2.33s)
--- PASS: TestLLMTier_OnlyLLMFilesReachAnLLM (2.33s)
--- PASS: TestBareTemp_NoCreationInTheBareSystemTempDirectory (1.56s)
--- PASS: TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain (2.33s)
--- PASS: TestTierPurity_UntaggedTestsSpawnNothing (2.34s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":59729959,"write_bytes":503606,"read_calls":12972,"write_calls":670,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":4.514733,"system_seconds":0.705554}
ok  	github.com/Knatte18/loomyard/cmd/lym	2.624s
gate test: tier0 builds with GOFLAGS="-trimpath -p=16", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier0 guard host farm:septim wait 122.7s discovered 111 passed 111 failed 0 skipped 0 wall 108.3s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T201323Z-tier0-1871417.log
gate test: started 2 test binaries in guard tier0
gate test: tier1 waits for a listed peer that can take it: the farm listener is draining: the lym binary was replaced: the farm listener is to be replaced by a new one
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build eb04cb4e8217 and this hub's is build 5853f43432d0, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
