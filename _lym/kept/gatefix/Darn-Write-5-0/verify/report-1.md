The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/landing-batch-misses-waiter/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/loomcli.TestFinalizeQueue_LandsABatch/ALeaderWhoseFixerChangePassedItsPreVerifyLandsAWaiterInOneBatchGate:
internal/loomcli/finalize_queue_integration_test.go:1265: entry of one = {Slug: Pair: RunID: PID:0 StartTime: TaskHead: RecordsHead: Message: TrueMerge:false JoinedAt:0001-01-01 00:00:00 +0000 UTC Outcome: Commit:}, false; want outcome "landed"

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
