```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff `e6b0dc58b..HEAD`. The review was read-only. I ran no tests, so every result below comes from stepping through the code.

**List: function or branch, case run, result**

`addpushsync_integration_test.go`
- **`BypassPush…`**, one unpushed records commit: the records side is proven. The code side has nothing to push, so its assertion holds without a push. Incorrect (finding 2).
- **`PrimePush…`**, unpushed code commit on the prime: correct. The bare tip is read before the commit and compared after it.
- **`AddParentForksFromThePair`**, first or second add fails: correct. `Fatalf` makes `t.Run` false and the flow returns.
- **`PushWaitsOut…`**
  - Lock held: correct. The lock is released before the exit code is judged, so a failed push leaves no held lock.
  - Lock free: correct. The wanted tips are taken before either push.
- **`AddAdoptsLivePairFromOrigin`**, both branches on origin only: correct.
- **`AddRefusesABranchThatHoldsOtherWork`**
  - Local row and leftover row: correct.
  - Add wrongly exits 0: correct. It reports the error and continues to the next row.
- **`unreachable`**, step fails after the URL change: correct. The cleanup sits on the subtest's own `t`, so the URL is restored before the next step.
- **`CheckoutRefusesUnreachableOrigin`**
  - Guard present: correct.
  - Guard gone, so a records branch is forked: caught by the exit code and the branch checks.
  - The text check cannot fail on a git error that prints the URL (finding 3).
- **`ReconcileRefusesUnreachableOrigin`**
  - Origin unreachable: correct. The pair's own `error` is read, so a failure elsewhere in the hub does not satisfy it.
  - `pairs` missing or nil: correct. The reason stays empty and the test fails.
  - Cleanup order (URL restored, then worktree removed): correct.
  - Same text-check weakness as checkout (finding 3).
- **`ShortnameKeepsTheRecordedName`**, another name given: correct.
- **`MergeStage…`**, tracked dirty file and no merge: correct. The file is restored in cleanup.
- **`PushPushesNothing`**, unpushed records commit: correct for the records side.
- **`SyncStillCommitsLym…`**, sync commits nothing: correct. HEAD would then be the `unpushed.txt` commit, and the check fails.
- **`SyncInATaskPair…`**, `_lym` absent in the pair: correct. `MkdirAll` creates it.
- **`pushSpawnedTargets`**, nil or absent `mutations`: correct. It returns an empty map.

`hubpull_integration_test.go`
- **`RunsOnceTheHolderReleases`**
  - Normal path: correct. `code` and `output` are read only after `<-done`.
  - `waitForTicket` or `Release` fails: incorrect (finding 1).
- **`DirtyPrimeStops…`**
  - After a passing first step: correct.
  - After a failed first step: it can block (finding 1).

Other changed tests
- **`TestInstallRequiredSeams`**: running, done, non-JSON `Unfinished` and non-JSON `Rewind` are all correct. The file is compared with the last bytes written.
- **`TestCommand_HubWithoutItsBolt…`**, same-tree and empty-tree tags in either map order: correct.
- **`TestCommand_RemoveScenario`**: owed landing, lost ledger and dropped landing are correct. A failure in the first step ends the flow.
- **`TestCommand_CleanupRemoveScenario`**, a step fails: correct. The loop returns.
- **`TestCommand_Anchor`**, both subtests: correct. Each holds the sink read lock and resets the sink.
- **`TestAcquireBranchLock_…`**, each row: correct. The ledger is emptied per row, and the locked-ledger row comes last.
- **`TestCommand_CloneFlow`**, clone step fails: correct. The flow returns before it uses `hubPath`.

Support code
- **`SetPairPushForTest`** with no return value: correct. Its only caller ignores the result.
- **`WorktreeSeamRecorder.record`** without `onMade`: correct. It still records under the lock, and no caller of `OnMadeDo` is left.

**Findings**

1. **LOW, design**: `internal/fabriccli/hubpull_integration_test.go:84-105`
   - **Summary:** When the first step fails before its release, the prime's parent lock stays held and the pull goroutine is never ended.
   - **Case:** The pull queues later than the 30 s deadline, so `waitForTicket` calls `Fatalf` at line 60. The subtest ends without reaching `store.Release` at line 102.
   - **Effect:** The holder is this live test process, so its lock still counts as held. The goroutine from line 91 keeps waiting on it. The parent test does not check the first `t.Run`'s result, so `DirtyPrimeStopsAndFailsTheVerb` runs its own `pull --hub` at line 129. That pull queues on the same lock with no cancellation and can block until the binary's timeout, which hides the real failure.
   - **Regression:** The old test had `defer release()` and `defer cancel()` around this wait, and it reported a pull that returned early with its output. The new one has none of these.
   - **Fix:** Register the release with `t.Cleanup` right after the acquire, wait for `done` there too, and end the test when the first step fails.
   - **Evidence:** lines 60, 84-105, 121 and 129; `git show e6b0dc58b:internal/fabriccli/hubpull_integration_test.go`, the `tt.holdLock` case; `internal/parentlock/acquire.go:117-160`, a loop that ends only on a grant, an error, a pause or a cancelled context.

2. **LOW, design**: `internal/fabriccli/addpushsync_integration_test.go:42-61`
   - **Summary:** The bypass step's name and comment say both upstreams advance, but the code side has no unpushed commit.
   - **Case:** Only `PrimeRecords()` gets a commit (line 43). The prime's code HEAD is already origin's HEAD in a fresh copy.
   - **Effect:** A bypass push that ignored `--warp-path` would still pass line 59. The weakness is carried over unchanged from the deleted `pushsyncstatus_integration_test.go`.
   - **Fix:** Commit on the prime's code side in this step too, before the push.
   - **Evidence:** lines 43, 48 and 59.

3. **NIT, design**: `internal/fabriccli/addpushsync_integration_test.go:236, 248, 280`
   - **Summary:** The check that the error names origin can be met by the test's own path, `missing-origin`.
   - **Case:** Any git error that prints the remote URL contains "origin", whatever the verb's own text says.
   - **Effect:** The exit-code and branch checks still catch a lost guard, so only the wording is unguarded. The path name is carried over from the deleted `adoptremote_integration_test.go`.
   - **Fix:** Name the missing path without the word, such as `missing-remote`.
   - **Evidence:** lines 236, 248 and 280.

**Tool calls** (6; no throwaway repository created)
1. `addpushsync_integration_test.go`: my context held only a summary of it, not the body.
2. `requiredseams_test.go`, `hubpull_` and `reconcile_missingbolt_integration_test.go`: same reason.
3. `removelanding_` and `cleanupremove_integration_test.go`, plus the `export_test.go`, `testmain_test.go` and `testkit` diffs: same reason.
4. `anchor_`, `anchorqueue_integration_test.go` and `cli_test.go`: same reason. The output was cut off.
5. The saved output of call 4: to read the part that was cut off.
6. The pre-change `hubpull_` and `pushsyncstatus_` tests, `parentlock.Store.Acquire` and `runFabric`: to tell regressions from carried-over behaviour. The lock wait was one hop beyond the manifest.
