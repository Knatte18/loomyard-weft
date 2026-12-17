The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/held-back-push-during-landing/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/runpusher.TestSettleParent_UnrecordedLandingCommit/AnOlderRecordedLandingIsPushedWhileTheNewerRunIsStillLanding:
internal/runpusher/parent_settle_test.go:99: settleParent() error = <nil>; want runpusher: the parent step is owed

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
