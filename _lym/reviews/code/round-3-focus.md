---
round: 3
focus:
  - "PATTERN-test-stand-ins in internal/gatecli (farmattempt_test.go, farmroute_test.go, farm_test.go): does any test still hand-script or hand-write another repository module's state, records or output (scriptedLease, scriptedTree, trackedLease, scriptedLeaser, a listUntracked fake, a hand-written farmlisten.State), whether under those names or new ones?"
  - "PATTERN-test-stand-ins in internal/farmlisten (relay_test.go, socket_test.go) and internal/farmserve (runsession_integration_linux_test.go): does any test still play the other module's end of a connection (scriptedFarm, socketFarm, connectCaller, a scripted caller in checkOversizedResultIsDropped), whether under those names or new ones, or should a real listener or a server started through lymbin.StartFarm drive it?"
  - "Where the diff since the review base removes, moves or rewrites a farm test row: is each behaviour still covered by a test that would fail with the covered code broken, in particular low free space during a run, a slice-pressure kill, a memory-cap line, an oversized result, a run held mid-upload and an other-protocol refusal?"
  - "The tests that now drive a real listener or farm server: does each carry the lowest fitting tiergate.Require tier, start a farm server only through lymbin.StartFarm, keep shared support in an internal/testkit kit, and avoid timing or port assumptions that can pass or fail by chance?"
  - "Any production code changed to support these tests: is it correct, reachable from a main package, and free of functions only tests call?"
---
The open concern is the test stand-ins and what replacing them could lose.
