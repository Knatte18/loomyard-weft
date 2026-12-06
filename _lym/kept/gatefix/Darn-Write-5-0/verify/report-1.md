The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/go-kind-literal-reach/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild/a_prebuilding_tier_whose_targeted_package's_tests_do_not_use_the_lym_binary_builds_nothing:
internal/gatecli/test_integration_test.go:1595: records = [{Args:[build -C /tmp/lym-1000/rmimf/TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild188801770/002 -p 3 -trimpath -o /tmp/lym-1000/rkn28/lym-prebuilt-3758891082/lym ./cmd/lym] Build:true Cwd:/home/knatte/Code/loomyard-LYMHUB/go-kind...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
