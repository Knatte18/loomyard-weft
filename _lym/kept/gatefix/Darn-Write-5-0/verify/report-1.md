The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-setup-no-logon-task/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFarmPair:
internal/gatecli/pair_integration_linux_test.go:481: gate farm pair --ssh ssh://root@... = exit 1, {"error":"gate farm pair: resolve the SSH destination ssh://root@127.0.0.1:1 with `ssh -G`: exit status 255: Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf; way forward...
; want a refusal that the farm's server never runs as root

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
