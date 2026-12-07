The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-pair-per-host/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestFarmPair:
internal/gatecli/pair_integration_linux_test.go:527: waited 3.4s for 1 heavy-tree units
internal/gatecli/pair_integration_linux_test.go:683: gate farm pair with every package held printed "The farm machine at ssh://lymfarm@127.0.0.1:38281 already trusts this machine's key, but lacks gcc, jq, which this hub's runs need: run /srv/lf/3dud/tmp/lym-1001/rwknu/lym/farm-machines/127.0.0.1...
er SSH at ssh://lymfarm@127.0.0.1:38281: ssh: connect to host 127.0.0.1: Connection refused; the hub's gate calls start it once the farm machine answers over SSH\",\"farm_trusts_key\":true,\"hub\":\"tst\",\"listen\":\"0.0.0.0:40663\",\"listen_changed\":false,\"ok\":true,\"setup_script\":\"/srv/l...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
