The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-node-carrie-followup-8a4e8d/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_pass_whose_test_skipped_for_a_program_of_a_toolchain_the_run_got_fails:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:9: dotnet is not on PATH) on the farm, whose run had dotnet on PATH, so it fails; way forward: find why the farm...

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_lookup_error_names_its_program:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:3: exec: \"go\": executable file not found in $PATH) on the farm, whose run had go on PATH, so it fails; way for...

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_not-found-on-PATH_line_names_its_program:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:9: dotnet not found on PATH; set X to override) on the farm, whose run had dotnet on PATH, so it fails; way forw...

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_no-binary_line_names_its_program:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:30: no go binary on PATH) on the farm, whose run had go on PATH, so it fails; way forward: find why the farm run...

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_word_between_the_program_and_not_on_PATH_is_passed_over:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:37: go toolchain not on PATH) on the farm, whose run had go on PATH, so it fails; way forward: find why the farm...

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_pass_whose_test_skipped_for_node_fails_when_the_run_got_the_typescript_toolchain:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:12: node is not on PATH) on the farm, whose run had node on PATH, so it fails; way forward: find why the farm ru...

github.com/Knatte18/loomyard/internal/gatecli.TestFailOnCarriedToolSkips/a_pass_whose_test_skipped_for_the_hub_language's_program_fails:
internal/gatecli/farmroute_test.go:321: failOnCarriedToolSkips() line = "gate test: tier1 skipped 1 test for a missing program or host capability (first example.com/p TestA: a_test.go:9: dotnet is not on PATH) on the farm, whose run had dotnet on PATH, so it fails; way forward: find why the farm...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
