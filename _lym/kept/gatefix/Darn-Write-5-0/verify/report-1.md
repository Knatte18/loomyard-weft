The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/overrun-chase-live-gate/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds/ALiveGateProcess:
internal/dobbyengine/runstall_test.go:643: chased stalls mismatch (-want +got):
[]string(
- 	{"task overrun-Darn-Write-4"},
+ 	nil,
)

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds/AnAgentMidTurn:
internal/dobbyengine/runstall_test.go:643: chased stalls mismatch (-want +got):
[]string(
- 	{"task overrun-Darn-Write-4"},
+ 	nil,
)

github.com/Knatte18/loomyard/internal/dobbyengine.TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds/AnUnreadableAgentRead:
internal/dobbyengine/runstall_test.go:643: chased stalls mismatch (-want +got):
[]string(
- 	{"task overrun-Darn-Write-4"},
+ 	nil,
)

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
