The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-cli-misc/.lym/verify/verify-20.log

Failure lines:

gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's

Log tail:

--- PASS: TestAgentMessaging_NoEngineTool/Tree (0.46s)
--- PASS: TestAgentMessaging_NoEngineTool (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne (0.66s)
=== RUN   TestRegistration_AllModulesRegistered/discovered_non_empty
--- PASS: TestRegistration_AllModulesRegistered/discovered_non_empty (0.00s)
--- PASS: TestRegistration_AllModulesRegistered (0.65s)
--- PASS: TestSpawnObservability_ProductionSpawnsAreLogged (0.66s)
--- PASS: TestTolerantRecords_NoStrictJSONDecode/production_files_decode_records_tolerantly (0.43s)
--- PASS: TestTolerantRecords_NoStrictJSONDecode (0.01s)
--- PASS: TestInteractiveSpawn_NoHeadlessClaude (0.67s)
--- PASS: TestBareTemp_NoCreationInTheBareSystemTempDirectory (0.89s)
--- PASS: TestNoCgo_NoFileOfTheModuleImportsC (0.88s)
--- PASS: TestLLMTier_OnlyLLMFilesReachAnLLM (0.89s)
--- PASS: TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain (0.78s)
--- PASS: TestTierPurity_UntaggedTestsSpawnNothing (0.77s)
--- PASS: TestTierTags_OneTierPerTestFile (0.79s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":60260766,"write_bytes":503716,"read_calls":12982,"write_calls":669,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":3.849878,"system_seconds":0.382493}
ok  	github.com/Knatte18/loomyard/cmd/lym	1.006s
gate test: tier0 builds with GOFLAGS="-trimpath -p=16", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier0 guard host farm:septim wait 2.2s discovered 111 passed 111 failed 0 skipped 0 wall 9.3s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T074735Z-tier0-354684.log
gate test: started 2 test binaries in guard tier0
gate test: tier1 runs with env values that differ from this session's environment: GOFLAGS=-trimpath -p=16 -timeout=20m -parallel=12; a result of tier1 reflects the tier's values, not the session's; way forward: read the result under those values, or change tiers.tier1.env with "lym config gate" from the prime
# github.com/tree-sitter/tree-sitter-typescript/bindings/go
vet: $WORK/b726/_cgo_import.go:1:1: expected 'package', found 'EOF'
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 guard host farm:septim wait 2.1s discovered 0 passed 0 failed 0 skipped 0 wall 19.4s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T074757Z-tier1-354684.log
gate test: started 0 test binaries in guard tier1
gate test: --gate "darn-guards" lints no comments, so this call checked none; check them with `lym loom lint-comments --base bd32b873c27fe844edb8432f522f37333620cc5f`
gate test: failure report, every failure of this call:
guard tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T074757Z-tier1-354684.log:
  its output:
    # github.com/tree-sitter/tree-sitter-typescript/bindings/go
    vet: $WORK/b726/_cgo_import.go:1:1: expected 'package', found 'EOF'
gate test: the change touches cmd/lym/exitcode_test.go, cmd/lym/filelength_test.go, cmd/lym/jsonhelp_test.go, cmd/lym/main_test.go, cmd/lym/prerunlogging_test.go, cmd/lym/prerunseams_test.go, cmd/lym/shortcuts_test.go, internal/beamcli/cli_integration_test.go, internal/beamcli/create_integration_tes...
gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's
