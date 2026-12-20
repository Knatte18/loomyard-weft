These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/test-fold-heddleengine/.lym/verify/verify-2.log

Failure lines:

gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's

Log tail:

=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
=== RUN   TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
=== PAUSE TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServerLiteral
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServerLiteral (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/NoImport (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ServeOnAnotherType (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/ClientCall (0.00s)
=== CONT  TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector/CallUnderAlias (0.00s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne/Detector (0.04s)
--- PASS: TestBrowserServer_OnlyTheHubViewStartsOne (3.11s)
--- PASS: TestTierTags_OneTierPerTestFile (4.58s)
--- PASS: TestLLMTier_OnlyLLMFilesReachAnLLM (3.84s)
--- PASS: TestNoCgo_NoFileOfTheModuleImportsC (4.59s)
--- PASS: TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain (4.59s)
--- PASS: TestBareTemp_NoCreationInTheBareSystemTempDirectory (3.87s)
--- PASS: TestTierPurity_UntaggedTestsSpawnNothing (4.60s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":60269695,"write_bytes":503293,"read_calls":12983,"write_calls":671,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":4.205061,"system_seconds":0.353399}
ok  	github.com/Knatte18/loomyard/cmd/lym	4.888s
gate test: tier0 builds with GOFLAGS="-trimpath -p=16", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier0 guard host farm:septim wait 68.9s discovered 111 passed 111 failed 0 skipped 0 wall 28.9s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T074711Z-tier0-309863.log
gate test: started 2 test binaries in guard tier0
# github.com/tree-sitter/tree-sitter-typescript/bindings/go
vet: $WORK/b726/_cgo_import.go:1:1: expected 'package', found 'EOF'
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 guard host farm:septim wait 2.6s discovered 0 passed 0 failed 0 skipped 0 wall 9.8s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T074724Z-tier1-309863.log
gate test: started 0 test binaries in guard tier1
gate test: --gate "darn-guards" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 6f505cdba6fc98b5036cb6a3b286b8de81378134`
gate test: failure report, every failure of this call:
guard tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T074724Z-tier1-309863.log:
  its output:
    # github.com/tree-sitter/tree-sitter-typescript/bindings/go
    vet: $WORK/b726/_cgo_import.go:1:1: expected 'package', found 'EOF'
gate test: the change touches internal/heddleengine/boltreplay_integration_test.go, internal/heddleengine/render_integration_test.go, internal/heddleengine/seam_integration_test.go
gate test: failed runs: guard tier1 (exit 1); the exit code is guard tier1's
