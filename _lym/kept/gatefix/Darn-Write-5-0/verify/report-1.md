The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/creel-machine-mail-peer-links/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestFarmRunRoute:
cmd/lym/farmroute_enforcement_test.go:52: `PATTERN-gate-farm` violated: internal/creelcli/peermail.go imports github.com/Knatte18/lymnet/farmwire; a gate tier run reaches a farm only through its route
cmd/lym/farmroute_enforcement_test.go:52: `PATTERN-gate-farm` violated: lymnet/testkit/netkit/machinemail.go imports github.com/Knatte18/lymnet/farmwire; a gate tier run reaches a farm only through its route

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
