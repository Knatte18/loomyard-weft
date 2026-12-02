```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through one concrete case.

- **`TestRunFarmAttempt`**, with one shared rig and no `drains` branch. Case: the row "a cancelled call" runs `c.tree.after = c.cancel`. `hookedTree.Write` writes the tree, and `after` is not nil, so it cancels the call, which gives no verdict. With `after` nil (every other row), Write returns nil. Each row requests and releases its own lease against the one farm, and the rows run in order. `newFarmRig` still holds `farmTreeUnits` (`farmrun_integration_linux_test.go:98`). Correct.
- **`hookedTree.Write`** with the `delay` field removed. Case: the zero `hookedTree{worktreeTree: …}` at `farmattempt_integration_linux_test.go:316`, whose `after` is nil, takes no call, and a write error is returned unchanged. Correct.
- **`attemptCase`** with `beforeRun` removed. Its one caller after `RequestFarmLease` is gone and nothing else references it. Correct.
- **`TestRunFarmFallsBackAndRerunsLocally`** with `serverFlags`, `setup` and `refused` removed. Case: the "no farm up" row has `noFarm` true, so it calls `pair` and both lease-released checks are skipped. Case: the "low free space" row calls `startFarm(t)` with no flags. Its farm attempt releases the lease before the local attempt, so the check `!tt.noFarm &amp;&amp; !leaser.released` matches the old guard for every row that remains, since none had `refused` set. Correct.
- **`TestUses/AModuleTheCallerLacksIsDownloadedAndSent`**, where `uses("two", twoSums)` replaces `oneSums+twoSums`. The go.mod requires only `example.com/two`, so `twoSums` is the complete set and no subtest still depends on the deleted one. The third subtest still passes `oneSums+twoSums+ghost`. Extra go.sum lines do no harm, and the farm not holding `example.com/one` does not change that subtest's local-run outcome. Correct.
- **`TestBlocksOnTheFarm`**, which now uses the package-level `gateCall` in place of its local `call` type. The fields and their order are the same. Correct.
- **`TestFarmRunCancelsAStalledClientAndCarriesAPass`**. Case: the fixture is committed, then two lease runs go through `startLeaseRun`. Those runs only stream `worktreeTree{root: r.prime}.Write` to the farm and write nothing to the prime, as `farmrun…:287-305` shows. The tree stays clean, so the first `mustGate` records a pass on the farm and the second is carried. The lease runs leave no gate records, as the old check of one record before the merge showed. The check `len==2`, `[0]` passed on the machine and not carried, `[1]` carried keeps both old assertion sets. Correct.
- **`TestFarmStatusShowsAWaitThatMovesToThisMachineAndTheDownReason`**. Case: the lease takes every farm slot with `ExpectedSeconds` 100. The local slot is held as tier1, with records of tier1 at 600 s and tier0 at 10 s, so the call queues on the farm and gives `Queue==1`. The holder assertions now expect 100, which matches the request. Releasing the slot moves the call to this machine. That leaves `Queue==0` with the test's lease still a holder, and 3 records. Killing the server while the test's lease is still held then gives `!Up` with the no-farm reason. The `lease.Release` in cleanup runs after the kill and its error is discarded, which is harmless. Correct.
- **`reedAttachedClients`**, moved unchanged into `smoke_driverstrand_test.go`. Case: a session with no attached clients gives empty output, and `Fields` returns an empty slice, so before and after compare equal. A tmux failure is fatal. Correct.
- **`TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps`**, first and second bootstrap.
  - The `loom-operator` count is 0 after the first start.
  - The second start runs with `TMUX` set to reed's socket and pid, on a copy of `skipWalkPush`, so the shared slice is not aliased.
  - The second start must now exit 0 with `"ok":true`, which is stricter than the old exit-0 check, and the attached clients must be unchanged.
  - The follow and window checks that come after it are unchanged.
  - No production code under `internal/loomcli` or `internal/reedengine` reads `TMUX`, so setting it does not change the follow and window path those checks pin.
  
  Correct.
- **`TestSmokeBootstrapLifecycle`**, strand step. Case: after the concurrent starts, `findWatchdogPIDs(loc.HubPath)` is not empty. The watchdog is killed only in teardown (`smoke_test.go:101`), so nothing earlier in the test removes it. Correct.
- **`TestSmokeStepBootstrapWiring`**, wrong-parent subtest removed. The rest of the test is unchanged, and `fabricengine`, `os` and `shedrun` are still imported and used, since `go vet` passed. Correct.
- **`smoke_test.go`**, with `TestSmokeRunStandalone` and the `context` import removed. `killGoDriver`, `waitRunLockFree`, `poisonStatusFile` and `waitForCurrentProducer` all keep callers. Correct.

Findings: none. Every function and branch I ran gave the right result and no failure path was left inconsistent.

Tool calls:
1. Read `startLeaseRun`, the rest of the driver-strand test after its second bootstrap, and a grep for `TMUX` handling in `loomcli` and `reedengine`. My context held none of the three. I needed them to settle whether the carried pass stays carryable and whether `TMUX` changes the follow and window path.

I created no throwaway repositories.
