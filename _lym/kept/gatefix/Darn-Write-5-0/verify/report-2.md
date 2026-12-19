These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/land-notice-missing-on-landing/.lym/verify/verify-6.log

Log tail:

=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServerLiteral
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServerLiteral (0.00s)
--- PASS: TestSpawnRole_NoInlineRoleLiteral (4.23s)
--- PASS: TestTolerantRecords_NoStrictJSONDecode/production_files_decode_records_tolerantly (3.25s)
--- PASS: TestTolerantRecords_NoStrictJSONDecode (0.01s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne (4.23s)
--- PASS: TestInteractiveSpawn_NoHeadlessClaude (4.23s)
--- PASS: TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain (5.66s)
--- PASS: TestNoCgo_NoFileOfTheModuleImportsC (4.87s)
--- PASS: TestBareTemp_NoCreationInTheBareSystemTempDirectory (5.05s)
--- PASS: TestLLMTier_OnlyLLMFilesReachAnLLM (5.69s)
--- PASS: TestTierTags_OneTierPerTestFile (5.64s)
--- PASS: TestTierPurity_UntaggedTestsSpawnNothing (5.45s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":60286606,"write_bytes":504369,"read_calls":12997,"write_calls":670,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":4.42141,"system_seconds":0.341056}
ok  	github.com/Knatte18/loomyard/cmd/lym	6.236s
gate test: tier0 builds with GOFLAGS="-trimpath -p=16", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier0 guard host farm:septim wait 88.4s discovered 111 passed 111 failed 0 skipped 0 wall 76.1s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T205645Z-tier0-2530325.log
gate test: started 2 test binaries in guard tier0
gate test: tier1 waits for a listed peer that can take it: the farm listener is draining: the lym binary was replaced: the farm listener is to be replaced by a new one
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build f0f8dc96c44b and this hub's is build db05ed9faf4e, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
