The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-skipped-tes-followup-03762e/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_passing_farm_run_with_a_test_skipped_for_a_missing_program_runs_only_that_test_here:
internal/gatecli/farmroute_integration_linux_test.go:337: record 0 SkippedRerun = &{Tests:1 Binaries:0}; want &{Tests:1 Binaries:1}

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_test_moved_here_that_fails_here_fails_the_run:
internal/gatecli/farmroute_integration_linux_test.go:337: record 0 SkippedRerun = &{Tests:1 Binaries:0}; want &{Tests:1 Binaries:1}

github.com/Knatte18/loomyard/internal/gatecli.TestFallbacksOverAScriptedFarm/a_test_moved_here_that_skips_here_too_keeps_the_pass_from_being_carried:
internal/gatecli/farmroute_integration_linux_test.go:337: record 0 SkippedRerun = &{Tests:0 Binaries:0}; want &{Tests:0 Binaries:1}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
