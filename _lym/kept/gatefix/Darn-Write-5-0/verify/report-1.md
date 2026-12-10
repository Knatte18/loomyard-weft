The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tenter-wraps-each-agent/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/claudecli.TestOperatorVerbs_RegisterLoginAndRunOnAnAccount:
internal/claudecli/operator_test.go:108: login 3 = exit 0, "lym claude: shuttle.tenting could not be read (shuttle config: neither an anchor nor a board dir was told), so the session starts without tenter\n"; want exit 0 and no output, since an account with no login starts

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
