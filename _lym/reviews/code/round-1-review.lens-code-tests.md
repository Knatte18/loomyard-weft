```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, mapping each behaviour the diff adds or changes to the test row that would fail if it broke.

**Per behaviour → pinning test**

Core rules
- Failed-push way forward, merge, notice and filters: `TestFailedPushWayForward`, `TestMergeFailedPush`, `TestFailedPushFilters`; anchor read in `TestFailedPushRecord`.
- Required-seam refusal: `TestRefuseUnsupplied`, `TestOriginJudge`, `TestReconcileOrigin_RefusesAnUnsuppliedSeam`, `TestInstallRequiredSeams`.
- Push lock holder clause, side progress and loop rule: the three `pushlock_test.go` tests; live holder in `TestCoalesceFlagged_HolderRecordLivesWhileTheLockIsHeld`.
- `PushSide`/`JudgePush`: `TestPushSide`. Gaps are F6 and F7.
- `SingleAttempt` on an unreachable lookup: tier1 `SingleAttemptOverAnUnreachableOriginTriesOnce`. The tier0 rows are weak (F5).
- Records-side loop, run-ahead and tips-held rules: `TestRecordsSideLanding`, `TestRunAhead`.
- Origin record, beam mark and remote-only rules: `TestOriginRecordRules`.
- `OriginJudge`, `JudgeBranch`, `ClassifyEntries`: `TestOriginJudge`, `TestClassifyEntries`.
- `BranchStopWayForward`: rows or engine tests for rewound, rewritten, records-diverged, dirty, busy, live and anchor-stopped. None for code-diverged or gone (F3).
- Ended teardowns, entry merge, removed pairs and stale records: `TestEndedTeardowns` and the boardengine vanished-branch row.
- Move order, move verdict and records move state: `TestMoveVerdict`.

Engine and wiring
- `outcomeClassOf`: `TestOutcomeClassOf`.
- Push snapshot and phases: `TestPushClassified_Snapshot`.
- Reconcile snapshot: `TestReconcileOrigin_Snapshot` (behind only).
- Rewritten read from a real reflog: none (F2).
- Move record reaching the outcome: none (F1).
- Teardown seam error reaching the entry: none (F1b).
- Tracked-upstream ancestry reads: ceiling is held by the capped and held push rows; ahead and held have no discriminating fabric row (F4).
- Seam installer: `TestPersistentPreRunE_InstallsSeams`, `TestSnapshotReader_ReadsAHub`, `TestInstallRequiredSeams`. `Reserved` is not asserted (F9).
- Status codec: `TestStatusCodec`.
- `pairteardown` `childOnOrigin` decode: none (F8).
- Corrupt run status failing a reconcile: none found (F8).
- Printed mutations: coalesce, pair push, reconcile hub and ended rows.

**Findings**

- **F1 · MEDIUM · design · `internal/fabricengine/originreconcilemoves.go:426`**
  No reconcile test stands a move record any more. Dropping `outcome.MoveWayForward = moveWayForward`, or the `MoveInProgress` read feeding `facts.MoveStanding`, leaves every origin-reconcile test green. `TestMoveVerdict MoveRecordStands` uses a made-up fact.
  Evidence: grep of `writeMoveRecord`/`MoveWayForward` over tests finds no origin-reconcile user; the deleted row is in the `originreconcilemoves_integration_test.go` diff, and 7ca4a2f31's `Loosened-Check` admits the gap.

- **F1b · MEDIUM · design · `internal/fabricengine/originreconcileended.go:141`**
  The new `SeamTeardown` runner's `report.Error = err` has no test. Without it, a failed teardown reads `Removed: true`, and its branches are then dropped from the report. The deleted row "A teardown failing with another error…" was the holder. `TestEndedTeardowns` sets `Report.Error` by hand, and the boardengine rows only run a succeeding real teardown.
  Evidence: grep for `Teardown: func` and `entry.Error` across the reconcile test packages.

- **F2 · MEDIUM · design · `internal/fabricengine/originreconcile.go:276`**
  `facts.Rewritten = kind == rewriteRewritten` is unpinned. The "reads rewritten" integration row was deleted, and only a made-up `JudgeBranch` row remains, so a real replaced history could read `diverged` with all tests passing. D5 asks for a holder of the deleted assertion.
  Evidence: the `originreconcile_integration_test.go` diff and the 5186a6dab `Loosened-Check`.

- **F3 · MEDIUM · design · `internal/fabriccore/originjudge.go:244-255`**
  The `BranchDiverged` code-side case and both `BranchGone` cases (with a slug, and without one: "publish it again") of `BranchStopWayForward` have no row. Returning "" or the wrong prime form would pass.
  The commit cites `TestFailedPushWayForward` `CodeNotFastForward`/`CodeGone`, but those call `FailedPushWayForward`, not this switch.
  Evidence: the stop rows in `failedpush_test.go` cover rewritten, anchor-stopped prime and dirty records only. The remaining code-diverged integration assertions check state only (`originreconcilemoves_integration_test.go:357`, `originreconcile_integration_test.go:442`, `cleanup_integration_test.go:318`).

- **F4 · MEDIUM · design · `internal/fabricengine/pusherreads.go:61-72`**
  The kept `TestTipsOnOrigin` rows both expect `true`, so `HoldsTip` always true passes fabric's tests. No kept `TestRunCommitsAhead` row reads a tracked branch with an unpushed commit, so `LacksCommit` always false passes them too. The deleted rows were the only fabric holders of these git reads; `TestRunAhead` feeds made-up booleans.
  Only other modules' tests catch it incidentally (`adoptcli/adopt_integration_test.go:103`, `beamcli/dobbyleftover_integration_test.go:105`).
  Evidence: the `pusherreads_integration_test.go` diff.

- **F5 · MEDIUM · design · `internal/fabriccore/pushside_test.go:156-161`**
  `UnreachableOriginIsLookedUpOncePerDelayThenRecorded` and `SingleAttemptReturnsAnUnreachableOriginAtOnce` expect the identical trace and verdict, because the harness discards the waits and rereads (`:247`). Neither fails if the lookup retries zero times, or if `SingleAttempt` is ignored. Card 7 and D3 ask the tier0 row to pin both.

- **F6 · LOW · design · `internal/fabriccore/pushside.go:226-246`**
  The unseeded-board refusals for `FetchErr`, `CompareErr` and `RecordsBranchErr` have no row at any tier (grep for their texts over tests is empty). The new `refusalOverRead` wrapper (`pushclassified.go:143`), which keeps `errors.Is` reaching the read error, has no test either.

- **F7 · LOW · design · `internal/fabriccore/pushside.go:342`**
  A Bolt side's `NamespaceErr` returns unrecorded, unlike the other sides, and no row covers it. `FailedNamespaceReadIsOtherBeforeOriginIsRead` is records-side only.

- **F8 · LOW · design · `internal/pairteardown/runread.go:129-139`, `internal/fabricengine/originreconcileended.go:79`**
  The new decode in `childOnOrigin`, including its parse error, is only ever stubbed (`runread_test.go:78`). The new `decode <path>` error of `runRecorded` on a corrupt status record also has no test.

- **F9 · LOW · design · `internal/fabriccli/requiredseams.go:17`**
  `TestInstallRequiredSeams` checks `TreeStatusRel`, `LastMachine` and the prime run lock, but nothing asserts the `Reserved` adapter. D13's acceptance criterion asks that each adapter be tested against real shed data.

**Tool calls**
1. Grep of tests for the ahead/held verbs, `SingleAttempt`, teardown-error assertions and `hubRunReader`: the manifest held no test files outside the diff.
2. Grep of tests for move records, branch way forwards and unseeded-board texts: needed to find holders outside the diff.
3. Read of candidate holder tests (`SingleAttempt`, holder record, diverged code, other `TipsOnOrigin` drivers, transport row): untouched test bodies were not in context.
4. Grep of other modules' tests for held/unpushed behaviour, plus the transport backoff row: to check F4 and F8 holders.
5. Grep for line numbers of the cited sites: the diff pieces gave no file line numbers.
