The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-starts-own-server/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/lymnet/farmlisten.TestLeaseOfAFarmOfAnotherProtocolIsRefused:
relay_test.go:151: lease() error = "farmlisten: the farm on septim speaks protocol 1 and this listener protocol 18; way forward: so that it runs this build's `lym`, a newer signed release reaches the farm machine over the link from a deploy on either machine, and `lym peer list` on the farm mach...

github.com/Knatte18/lymnet/peerengine.TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot/PeerSetupScript:
peerengine_test.go:253: the peer setup script lacks "revision=4\n"
peerengine_test.go:253: the peer setup script lacks "\"$revision\" \"$boot\" 2222 'iojj3XQJ8ZX9UtstPLpdcspnCb8dlBIb83SIAbQPb1w=' >\"$file\""

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
