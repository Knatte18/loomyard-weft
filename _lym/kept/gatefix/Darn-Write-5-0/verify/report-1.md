The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/peer-placement-keep-off/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/farmserve.TestBeginProvisionRefusesWhatItCannotMeet/ARowKeptOff:
internal/farmserve/connection_test.go:440: provision state = {Ready:false Down:the farm takes no toolchain distribution from the caller: "1.24.0" is no go release the farm keeps}; want it down for a cause naming "septim keeps the go language row off itself"

github.com/Knatte18/loomyard/internal/gatecli.TestPlaceTier_FarmRequestLostWithTheFarm/AFarmRedialingIsWaitedForAndAskedAgain:
internal/gatecli/farmchoice_test.go:207: requests made = 1; want 2
internal/gatecli/farmchoice_test.go:210: placeTier() = {local:<nil> farm:<nil> cause:the connection to the farm on septim was lost code:0 farmMachine: farmThreads:0 choice:0x30022a523c70}; want a farm lease and no cause

github.com/Knatte18/loomyard/internal/gatecli.TestAwaitPeers/AFarmRedialingIsWaitedForUntilItIsBack:
internal/gatecli/farmchoice_test.go:128: awaitPeers() = route 1, farm "", waited false, the connection to the farm on septim was lost: a farm is expected to dial the listener soon; want route 1, farm "septim", waited true and an error holding ""

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
