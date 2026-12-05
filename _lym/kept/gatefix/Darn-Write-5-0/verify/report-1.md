The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/gate-pass-reuse/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_GreenCarry/an_--all_run_after_a_narrowed_pass_of_the_same_tree_runs_the_rest_and_names_both_runs:
internal/gatecli/scopes_integration_test.go:1496: tier invocations = []; want [["./lib"]]
internal/gatecli/scopes_integration_test.go:1502: --all = exit 0, record carried true, reused_from ["/tmp/lym-1000/r7c83/TestGateTest_GreenCarry941972668/001/container/warp-bare-LYMHUB/_bolt/.lym/gate/runs/20261205T211912Z-tier0-2853731.log"]; want a run of the rest naming "/tmp/lym-1000/r7c83/T...
internal/gatecli/scopes_integration_test.go:1507: green record = []; want a whole entry naming the runs ["/tmp/lym-1000/r7c83/TestGateTest_GreenCarry941972668/001/container/warp-bare-LYMHUB/_bolt/.lym/gate/runs/20261205T211917Z-tier0-2859580.log" "/tmp/lym-1000/r7c83/TestGateTest_GreenCarry94197...

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_GreenCarry/an_--all_run_runs_after_a_committed_non-inert_change_although_a_whole_ancestor_is_green:
internal/gatecli/scopes_integration_test.go:1535: tier invocations = []; want [["./..."]]

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_GreenCarry/an_--all_run_on_a_dirty_tree_runs_whole_although_the_history_is_inert-only:
internal/gatecli/scopes_integration_test.go:1542: tier invocations = []; want [["./..."]]

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_CardScope/--card_skips_a_//lym:watch_test_of_a_card's_package_that_no_change_since_the_parent_merge_base_concerns,_and_runs_it_once_one_does_or_with_no_parent_branch:
internal/gatecli/scopes_integration_test.go:1052: tier invocations = [["./watched" "-skip" "^(TestWatched)$"]]; want [["./watched" "-skip" "^(TestWatched)$"] ["./guardpkg" "-run" "^(TestGuard)$"]]
internal/gatecli/scopes_integration_test.go:1058: tier invocations = [["./watched"]]; want [["./watched"] ["./guardpkg" "-run" "^(TestGuard)$"]]

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_GreenCarry/a_changed_inert_paths_list_voids_the_entries_an_inert_carry_would_use:
internal/gatecli/scopes_integration_test.go:1557: tier invocations = []; want [["./..."]]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
