The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-out-2-machine/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gaterun.TestPrebuildLymKeyedBySource/UnknownStampBuildsAgain:
internal/gaterun/prebuild_integration_test.go:103: PrebuildLym() first error = /tmp/lym-1000/r5gin/TestPrebuildLymKeyedBySourceUnknownStampBuildsAgain4180884091/003/go build -C /tmp/lym-1000/r5gin/TestPrebuildLymKeyedBySourceUnknownStampBuildsAgain4180884091/001 ./cmd/lym: fork/exec /tmp/lym-100...

github.com/Knatte18/loomyard/internal/viewcli.TestViewHalts_HeaderSwitchesAndInboxActionsAct:
internal/viewcli/actions_linux_integration_test.go:159: start lym view serve: fork/exec /tmp/lym-1000/rb4kd/TestViewHalts_HeaderSwitchesAndInboxActionsAct369662116/002/lym: text file busy

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
