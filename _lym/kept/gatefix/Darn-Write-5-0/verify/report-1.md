The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/loomcli.TestPusherDeps/APairPushesItsPairForItsSlugInsideThePair:
internal/loomcli/pusher_test.go:186: pushRun calls = [{prime:0x229345c446c0 l:0x229345c44740 slug:task push:{LockWait:30000000000 TeardownWait:30000000000 OwedUnrecorded:true SingleAttempt:true InsidePair:true Parent:<nil> PrimeRecords:false CodeCeiling: RecordsBranch: BackoffSleep:<nil> Notifie...

github.com/Knatte18/loomyard/internal/loomcli.TestPusherDeps/ThePrimePushesItsOwnRecordsNamingNoRun:
internal/loomcli/pusher_test.go:186: pushRun calls = [{prime:0x229345c446c0 l:0x229345c446c0 slug: push:{LockWait:30000000000 TeardownWait:0 OwedUnrecorded:true SingleAttempt:true InsidePair:false Parent:<nil> PrimeRecords:false CodeCeiling: RecordsBranch: BackoffSleep:<nil> Notifier:<nil> Conte...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
