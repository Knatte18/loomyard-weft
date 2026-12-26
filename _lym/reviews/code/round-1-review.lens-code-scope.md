```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the board entry, and each goal point back to the changes.

**Decisions**

The record alone is the answer key. Its goal points are G1–G5 plus GD, the change-description paragraph. It has no `Added after Discussion` entries.

**Per change**

| Change | Traces to |
|---|---|
| `slackengine/holder.go` `payOwed` drops the debt before the write and owes it again on failure | G3, `TestSocketHolder/ABlockedHintWriter…`, listed 2 times; a production race, which G3 allows |
| `slackengine/holder_test.go`: `hintWriter` blocks after its write, and the block is set before the start | G3, same test; it drives the race on every run |
| `oslock.go` `AcquireWriteWithin` tries once first | G3, `TestHubCatchUpFlow…/An unreachable prime origin…`, listed once (the rig's `LockWait` is 5 ms, `flowrig_integration_test.go:505`) |
| `lock_test.go`, new zero-wait row | Forced by the `oslock.go` change (its coverage) |
| `recordsgit.go`, `HoldRecordsWriteLock` comment | Forced: the `oslock.go` change made the old sentence false |
| `pairteardown/cancel_test.go`, `contendedWait` comment | Forced: same reason |
| `creelengine/deliver_test.go`, gate on the pane read | G3, `PersistingStallIsToldOnce…`, listed once |
| `gatecli/run.go` and `build.go`, `buildClock` seam | Forced by the `TestRunBuild` fix, which needs a clock the test can hold |
| `gatecli/tierrun_test.go`, `clockOnceCounted` | G3, `TestRunBuild/ABuildThatOutlivesItsTimeout`, listed once |
| `farmroute_integration_linux_test.go`, `ExpectedSeconds` read from the record | G3, `TestFallbacksOverAScriptedFarm`, kept-off row, listed once |
| `gitexec_unix_test.go`, deadline waits for the count | G3, `TestRun_RemoteBounds`, listed once |
| `testmain/snapshot_linux_test.go`, wait for the child's command line | G3, `TestSnapshotProcesses…`, listed once |
| `peerservice/discovery_test.go`, `freePort` | G3, two `TestJoinedMachinesLinkAndNoOtherDoes` rows, each listed once, same landing (f76f5019d) |

No change is without a decision or a change that forces it.

**Per decision**

- **G1, read the lists:** done. I read the flaky lists again from the landing commits since 2026-12-12, up to the merge base. Every listed test is in the change description, and its counts match.
- **G2, leave out the fixed or removed tests:** no code. I checked part of the table against history:
  - **Fixed after their last listing:**
    - `hubview`: 5743a4314
    - `reedcli`: 14742590d
    - `testcover`: 723a01c6a, last listed in d5b66a9d1
    - `viewcli` `TestViewFarm…`: 35508e5f8
    - `shedverbs` `TestUntilStop…`: 28edc3ae6
    - `gaterun`: 6c65d596b
    - `peerservice` `AnIntroductionOfABlockedMachine…`: 27a6a53c0
  - **Moved or folded in rewrites:** the `claudeengine` python row went into `pythonDenyRows` (e22526669), and the `shedverbs` child-tree test into `TestLoopIntegration_ProcessTree` (1c56e8f40). d135580de also names that child-tree case as failing on what it changed. I did not establish the cause of the `claudeengine` failure.
  - **Name no longer in the tree:** the `cardverify`, `boardserve` and `farmserve` tests, and the `peerservice` `RecordsOffers…` test.
  - **Not certain:** for `TestViewHalts…` the description itself calls the match only "the likely one".
- **G3, fix the rest:** the nine tests above. The two others left, in `loomcli` and `TestBridgeSend`, are not fixed and go to G5.
- **G4, no loosening, longer limits, retries, skips or stand-ins:** a constraint, so no change builds it. It is why the `loomcli` fix was left, since that fix raises a limit from 100 ms to 10 s. Whether each changed test still holds its check belongs to the other lenses.
- **G5, notes for what is left:** the board entries T16 (`fixture-kill-wait-flake`) and T17 (`bridge-first-send-flake`), both filed by this run with what was found.
- **GD, the change description:** it names each test, its count, its cause and what was done.

**Findings**

None in this lens.

**Outside this lens, for the handler**

- No commit in the range carries a `Root-Cause:` trailer, which the rubric's "Root cause of a bug fix" asks for.
- T16 and T17 now read as `kind: task` and released. I can't tell from the board output who promoted them.

**Tool calls (6)**

1. Flaky-list lines per landing commit with dates. My context had only totals, cut to 25 lines per list.
2. Commit history of the packages the description calls already fixed, and whether the test names still exist. Not in context.
3. The `gaterun` and `reedcli` diffs after their listings, and four commit messages. Needed to check the "fixed" claims.
4. Function-level history of six tests called fixed. Same reason.
5. The relay test's refusal rows, its later diffs, and commit messages that name the listed tests. The test name is composed at run time, so the name search had missed it.
6. The later diffs of the `claudeengine`, `shedverbs` and `reedcli` test files. Function-level history had returned nothing for two of the tests.

I created no throwaway repository.
