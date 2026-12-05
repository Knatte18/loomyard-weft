The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/full-digest-skip/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/reportengine.TestCompute_ReadsBattenStatusesOnlyOverEachRunsSpan/a_run_whose_seed_lies_before_the_walk's_first_lookback_widens_the_walk_by_doubling_it_and_reads_its_span_once:
internal/reportengine/runs_test.go:329: reads at l270 = 2; want 1

github.com/Knatte18/loomyard/internal/reportengine.TestCompute_ReadsBattenStatusesOnlyOverEachRunsSpan/a_reused_slug's_run_in_the_window_reads_its_span_and_the_status_before_its_seed,_and_none_of_the_earlier_run's:
internal/reportengine/runs_test.go:329: reads at b302 = 2; want 1

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:413: lym board upsert: Long is 2052 bytes; the cap is 2000, so move the long page into the package doc

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
