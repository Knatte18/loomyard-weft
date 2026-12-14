The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/scoped-gates-miss-breaks/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_ScopeFlows/--card_runs_tier1_over_a_card's_package_whose_tier1_test_file_the_change_edits,_then_vets_the_card's_packages_per_module,_before_the_guard_step:
internal/gatecli/scopes_integration_test.go:594: tier invocations = [["./lib"] ["."] ["./lib"] ["vet" "-tags" "tier1" "./lib"] ["vet" "-tags" "tier1" "."] ["vet" "-tags" "tier0" "./user"] ["./guardpkg" "-run" "^(TestGuard)$"]]; want [["./lib"] ["."] ["./lib"] ["vet" "-tags" "tier1" "./lib"] ["ve...
internal/gatecli/scopes_integration_test.go:596: tier0 run record = {Worktree:/srv/lf/q2yk/tmp/lym-1001/ri02w/TestGateTest_ScopeFlows2620531017/001/container/warp-bare-LYMHUB/pair Slug:pair TierList:[0 1] GateKey:card Tier:0 Command:'/srv/lf/q2yk/tmp/lym-1001/rogff/go-build1332109234/b001/gatecl...
otices:[] BudgetRerun:[] Placement:0x8307c92480}; want the card scope form and gate key card

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_LiveFlowsOverOneHub/--guards_refuses_a_package_directory_the_scan_cannot_read:
internal/gatecli/test_integration_test.go:1485: stdout "gate test: --guards over explicit targets runs no test of the packages the change reaches: the worktree has no parent branch to diff from\n{\"error\":\"gate test: the guard step cannot list the packages of /srv/lf/q2yk/tmp/lym-1001/ri02w/Te...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
