The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/agent-rc-on/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/reedengine.TestStrandRemoteControlVia/MarkedStrand:
internal/reedengine/remotecontrol_test.go:109: strandRemoteControlVia("ly:orch") = false, false; want true, true

github.com/Knatte18/loomyard/internal/reedengine.TestStrandRemoteControlVia/FailedListing:
internal/reedengine/remotecontrol_test.go:101: strandRemoteControlVia error = <nil>; want it to contain "read the RC mark of ly:orch"

github.com/Knatte18/loomyard/internal/reedengine.TestStrandRemoteControlVia/UnmarkedStrand:
internal/reedengine/remotecontrol_test.go:109: strandRemoteControlVia("ly:slug:darn") = false, false; want true, false

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
