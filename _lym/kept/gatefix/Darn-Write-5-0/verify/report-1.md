The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-ssh-without-root/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmwire.TestDecodePairing/FieldNames:
internal/farmwire/pairing_test.go:220: ProvisionState JSON field names = ["ready" "down"]; want ["ready" "installed" "down"]

github.com/Knatte18/loomyard/internal/farmserve.TestServerReusesItsRAMRoot:
internal/farmserve/ramroot_integration_linux_test.go:127: entries after start 2 = ["builds" "gocache" "lymfarm.log" "trees"]; want ["gocache" "lymfarm.log"]
internal/farmserve/ramroot_integration_linux_test.go:127: entries after start 3 = ["builds" "gocache" "lymfarm.log" "trees"]; want ["gocache" "lymfarm.log"]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
