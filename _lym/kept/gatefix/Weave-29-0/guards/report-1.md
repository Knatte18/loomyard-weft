The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-shuttle/.lym/verify/verify-10.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestTierTags_OneTierPerTestFile:
cmd/lym/tiertags_test.go:40: `PATTERN-test-speed` violated:
internal/shuttleengine/limitrule_test.go: TestLimitRules does not open with tiergate.Require(t, N) naming its tier

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
