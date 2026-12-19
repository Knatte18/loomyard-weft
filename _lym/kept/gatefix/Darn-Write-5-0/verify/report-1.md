The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/deploy-race-two-landings/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/tools/deploy.TestSignRelease/EmptyDirectoryWithNoConnectedFarm:
tools/deploy/release_test.go:67: signRelease() error = the installed lym carries no revision stamp, so it is not known to be the commit  being released; way forward: deploy from a checkout whose `.git` is a directory, without `-buildvcs=false` in GOFLAGS; want one naming "lym gate farm pair"

github.com/Knatte18/loomyard/tools/deploy.TestSignRelease/HeldReleaseSignsAboveItsSerial:
tools/deploy/release_test.go:72: signRelease() error: the installed lym carries no revision stamp, so it is not known to be the commit  being released; way forward: deploy from a checkout whose `.git` is a directory, without `-buildvcs=false` in GOFLAGS

github.com/Knatte18/loomyard/tools/deploy.TestSignRelease/FarmNamingNoneSignsAtTheTime:
tools/deploy/release_test.go:72: signRelease() error: the installed lym carries no revision stamp, so it is not known to be the commit  being released; way forward: deploy from a checkout whose `.git` is a directory, without `-buildvcs=false` in GOFLAGS

github.com/Knatte18/loomyard/tools/deploy.TestSignRelease/EmptyDirectorySignsAboveTheFarmsSerials:
tools/deploy/release_test.go:72: signRelease() error: the installed lym carries no revision stamp, so it is not known to be the commit  being released; way forward: deploy from a checkout whose `.git` is a directory, without `-buildvcs=false` in GOFLAGS

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
