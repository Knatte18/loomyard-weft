The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/action-entry-kind/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/configcli.TestConfigOverRealHub/hub-wide_write_guard:_prime_under_no_strand_name_is_allowed_setting_an_action's_script:
internal/configcli/configcli_integration_test.go:247: lym config action --set scripts.deploy.command=./deploy.sh --layer default = 1; want 0; output: {"error":"unknown config key(s): scripts.deploy.command (known: scripts.\u003cname\u003e); /srv/lf/ubij/tmp/lym-1001/rjxnl/TestConfigOverRealHub85...

github.com/Knatte18/loomyard/internal/configreg.TestKeyNames_StringLiteralsNameEveryConfigKeyWithItsModule:
internal/configreg/keynames_enforcement_test.go:284: internal/actionconfig/config.go:119: string literal names config key timeout_min without its module; name it as arras.plan.timeout_min or loom.review.timeout_min or loom.friction.timeout_min or motif.discussion.timeout_min

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:423: lym config: Long is 2003 bytes; the cap is 2000, so move the long page into the package doc

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
