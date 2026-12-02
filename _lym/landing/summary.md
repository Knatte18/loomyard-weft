# Cut gatecli's farm tests and loomcli's smoke tests to fewer broad ones

`internal/gatecli` and `internal/loomcli` each took over a minute per test run.
Most of that time went on fixtures: each farm integration test in gatecli starts a hub, a listener and a farm server, and each smoke test in loomcli starts a wired hub and a tmux server.
This change only deletes and merges tests.
A check that needs no fixture of its own joins a test that already builds one,
and a test or row is dropped when another test already reaches the same behavior.
No production code changes.

## gatecli

- `TestRunFarmAttempt` loses the rows that other farm tests already cover:
  - the two drain-refusal rows, which each started a second farm and made the test hold twice the heavy-process allowance;
  - the passing and failing `go test` rows, which paid a cold Go build on the farm.
    `TestFarmRunMatchesLocal` already checks a farm run's verdict and failures against a local run.
  - the low-free-space row, which `TestRunFarmFallsBackAndRerunsLocally` also drives.

  The remaining rows share one farm and run no Go build.
- `TestRunFarmFallsBackAndRerunsLocally` starts a farm per row, so it loses three rows:
  - the refused lease, since the no-farm row already covers a fallback before the run starts;
  - the unsendable tree, since `TestRunFarmAttempt` keeps a row for it;
  - the single resource shortage, since the double-shortage row also takes the rerun path.
- `TestFarmRunPassIsCarried` becomes the last step of the stalled-client test, now `TestFarmRunCancelsAStalledClientAndCarriesAPass`.
  That test commits its fixture first, so its final pass on the farm can be carried.
- `TestFarmWaitMovesToThisMachineWhenItsSlotFrees` merges into the farm status test, now `TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason`.
  The status test now checks the holder, the held slot and both waits while the call waits on the farm,
  then frees the local slot, sees the call move to this machine, and kills the farm to check the down reason.
- `TestFarmRunGetsTheModulesItLacks` drops the subtest whose module came from the caller's own cache.
  The download subtest still sends a module to the farm, and the subtest where the caller cannot get the module still runs the tests locally.

## loomcli

- The watchdog check from `TestSmokeWatchdog_StartSpawnsTheDaemon` moves into the strand step of `TestSmokeBootstrapLifecycle`.
- The checks from `TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand` move into `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps`:
  that test's second bootstrap now runs with `$TMUX` naming reed's own server and asserts an ok envelope with the attached clients unchanged,
  and it checks for no `loom-operator` strand after the first bootstrap.
  `smoke_starttail_test.go` is gone.
- `TestSmokeRunStandalone` is dropped.
  The driver that `loom start` spawns runs the same machine.
  The lifecycle's died-driver step already checks that a poisoned status file stops it and that its log names the invalid state.
  `internal/shedengine`'s `TestRun_ProducerError` covers which row a failure is recorded against.
- `TestSmokeStepBootstrapWiring` drops its wrong-parent subtest, which built a second hub.
  The pre-bootstrap smoke test also drives a wrong-parent seed.

## Design decisions

- `TestFarmRunCutMidRunRerunsLocally` stays.
  A farm server that dies mid-run and is then read as a pass would land untested code, so this test guards something critical.
- `internal/fabricengine` is out of scope, since its tests are being cut by a separate engine redesign.
- `docs/benchmarks/test-redundancy.md` still lists the removed tests until its next regeneration.
  Its entries for them are "out of process" notes, not verdicts any code reads.

## Merge danger

**Door:** two-way
**Blast radius:** tests
