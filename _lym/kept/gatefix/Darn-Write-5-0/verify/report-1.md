The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-run-tier-language/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_test_the_farm_is_expected_to_skip_runs_here_beside_the_farm_run:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_skipped_subtest_no_earlier_run_skipped_runs_alone_here_after_the_farm_run:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/an_expected_test_that_passes_on_the_farm_and_fails_here_fails_the_run:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/an_expected_test_that_passes_on_the_farm_and_skips_here_stands_on_the_farm's_verdict:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_farm_run_that_crashes_ends_the_local_run_beside_it_before_the_rerun:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_full_pool_here_holds_up_the_expected_tests_and_not_the_farm_run:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/an_expected_test_whose_package_is_gone_starts_nothing_here:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_rerun_of_a_shared-build_tier_builds_locally_before_it_runs:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_rerun_of_a_shared-build_tier_whose_local_build_fails_runs_no_command:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_farm_run_over_the_package_budget_whose_re-run_the_farm_refuses,_re-run_on_this_machine_within_it:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_refused_budget_re-run_that_gets_no_local_slots_files_no_finding:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_refused_budget_re-run_that_cannot_start_locally_files_no_finding:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_refused_budget_re-run_whose_local_build_fails_fails_the_run_and_files_no_finding:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_farm_run_over_the_package_budget_whose_re-run_has_no_verdict_on_the_farm,_re-run_on_this_machine:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_passing_farm_run_with_a_test_skipped_for_a_missing_program_runs_only_that_test_here:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_test_moved_here_that_fails_here_fails_the_run:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_test_moved_here_that_skips_here_too_keeps_the_pass_from_being_carried:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_test_moved_here_that_gets_no_local_slots_fails_the_run:
internal/gatecli/farmroute_integration_linux_test.go:499: lease request = {RunID:0 Slots:1 Priority:2 ExpectedSeconds:0 Worktree:/srv/lf/1y2y/tmp/lym-1001/rtpil/TestFallbacksOverAScriptedFarm1897087762/001/container/warp-bare-LYMHUB/warp-bare Tier:tier6 Language:go Dependencies:[] Peer: Storage:...

More failures are in the full log.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
