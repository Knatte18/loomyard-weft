The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-login-outside-session/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/viewcli.TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds:
internal/viewcli/farm_linux_integration_test.go:261: outcomes = [{Hub:farmed Key:farm Action:farm Ended:2026-12-15 16:59:11.762944776 +0100 CET Refusal:} {Hub:farmed Key:placement Action:placement Ended:2026-12-15 16:59:12.441767356 +0100 CET Refusal:} {Hub:farmed Key:throttle:127.0.0.1-42683 Ac...
internal/viewcli/actions_linux_integration_test.go:87: lym view serve:
lym view serve pid 175918
lym view serve exits: stopped
{"ok":true}

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
