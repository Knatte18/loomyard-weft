The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/drop-hub-max-runs/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/configsync.TestDecideHubBaseFile_SeedsFromHubPrimeOrTemplate/beam_default_absent_seeded_from_a_prime_holding_only_per-task_keys_starts_as_the_header-only_base:
internal/configsync/configsync_test.go:803: hub file = "pull_request: \"off\"\n"; want it to contain "# This file holds the hub's tuned values over lym's template.\n"
internal/configsync/configsync_test.go:808: hub file = "pull_request: \"off\"\n"; want it not to contain "pull_request"

github.com/Knatte18/loomyard/internal/configsync.TestDecideHubBaseFile_SeedsFromHubPrimeOrTemplate/beam_default_absent_is_seeded_from_the_prime_without_its_per-task_keys:
internal/configsync/configsync_test.go:808: hub file = "autonomy: halts\nmax_runs: 5\n"; want it not to contain "autonomy"

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
