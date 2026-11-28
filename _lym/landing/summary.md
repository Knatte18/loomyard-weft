# fabric: move push and origin-reconcile rules into fabriccore

The rules for push classification and retries, the pair push, the push lock holder, failed-push records and the origin reconcile now live in `internal/fabriccore`, as pure functions over a snapshot that return a refusal, an action list or a request for the next read.
`internal/fabricengine` reads the snapshot, runs the actions and asks again.
The aim is that these rules can be tested without building repositories.
The public verbs are meant to refuse, print, write and push as before.

## Design

- **What stays in the engine:** locks, the destructive guards, the live-pair probe just before an origin move, and the mapping from git errors to outcome classes (`outcomeClassOf`).
- **Retries** are core decisions: each backoff is a wait action, and the ended-run teardown is a seam-call action whose report feeds the next answer.
- **Protected refusals:** a protected refusal of the push itself keeps the rejection path, including the retry.
  A protected refusal of the leased reset is its own outcome, `protected_unrejected`, which records `other` and fetches nothing more.
- **Required seams:** run-record paths, the prime run lock and the status codec are installed once per process through `SetRunRecordPaths`, `SetRunLocks` and `SetStatusCodec`.
  Each setter takes nil and returns a restore.
  `fabriccli.InstallRequiredSeams` installs all three; `cmd/lym/main.go` calls it at start, and `internal/hubforge` once per test binary.
- **Unset seams refuse before acting.**
  `ReconcileOrigin` refuses before any lock or remote call.
  `PushPairAnchored` and the coalesced push refuse before the push lock.
  `OriginRunStatus` and `OriginCodeTip` refuse before reading.
  `OriginParentRunStatus` and `OriginBattenStatus` refuse unset run-record paths too, but only after they have fetched.
- **Status records cross as bytes.** `OriginRunStatus` returns the record's bytes, and `internal/pairteardown` decodes them.
  The codec answers `LastMachine` and `Recorded`, implemented by `shedengine.StatusLastMachine` and `StatusRecorded`.
- **The shed cut is partial.** The takeover read, `OriginParentRunStatus`, `OriginBattenStatus`, the replay's Finalize check and other engine files outside the push and origin-reconcile code still import `shedrun` or `shedengine`.
- `PATTERN-fabric-boundary` now says the executor records the same `Mutations` entries as before, and destructive primitives stay in `destroy.go`.
- **Test support:** `gitkit.CommitOnBare`, `fabrickit.EntryOf` and `BranchOf`, `boardkit.BoardFile` and `hubforge.InstallRequiredSeams` are new.
  `replay_integration_test.go`, which belongs to the replay code, changes to use `CommitOnBare`.

## Tests

Test lines in `fabricengine`, `fabriccore`, `fabriccli` and `fabrickit` together: 2180 added, 2502 removed.
`fabricengine` alone: 457 added, 2501 removed.
`boardengine` gains 1241 and `shedengine` 61, so test code across the whole change grows.

### New tests, and the rule each guards

Core table tests:

- `TestRefuseUnsupplied`: the unset-seam refusal.
- `TestPushSide`: a push's actions, retries, stop and verdict.
- `TestRecordsSideLanding`: when the records side is pushed again, and how an unpushed side is classed.
- `TestRunAhead`: whether a run is ahead of origin or its tips are held there.
- `TestFailedPushWayForward`, `TestMergeFailedPush`, `TestFailedPushFilters`: a record's way forward, its merge and notice, and which records leave a push owed or refused.
- `TestDescribePushLockHolder`, `TestSidesProgressed`, `TestFlaggedLoopNext`: the busy clause, coalescing progress and re-acquiring.
- `TestOriginRecordRules`: the beam mark, the origin-record read and the remote-only walk.
- `TestOriginJudge`, `TestClassifyEntries`: what the reconcile reads and fetches, branch verdicts and entry classification.
- `TestMoveVerdict`: move order and whether each branch moves.
- `TestEndedTeardowns`: which ended pair is torn down next and what it reports.

Elsewhere:

- `TestStatusCodec` (shed): the two codec answers over bytes shed's writer wrote.
- `TestInstallRequiredSeams` (`fabriccli`): the installed adapters match what shed writes and locks, and unset seams refuse reads and pushes.
- `TestReconcileOrigin_RefusesAnUnsuppliedSeam`: a refused reconcile reads and moves nothing.
- `TestReconcileOrigin_Snapshot`, `TestPushClassified_Snapshot`: what each flow reads, with no extra origin read.
- A required-seams row in the snapshot reader's test, and new class rows in `TestOutcomeClassOf`.

### Moved to `internal/boardengine`, and the rule each row alone guards

`TestReconcileOrigin_EndedRuns`:

- A teardown refusing uncommitted work: the error reaches the entry.
- Done entry with a local pair: one real teardown and the exact mutations.
- No local pair: ended without teardown, two `ls-remote` calls.
- Finalize before the parent merge: ended while the parent fast-forwards.
- The pair's run record (past the merge, at `Raddle-File`, sent back to `Raddle-Write`): which record state ends a pair.
- `Raddle-File` with a pruned done entry: not ended.
- Removed entry, including at `Raddle-File`: ended as removed.
- Entry only the local board holds: not ended.
- Pair with no run record: never torn down.
- Run scope: ends its own run by the parent's work, calls no teardown.
- Earlier snapshot tag: sets `EarlierSnapshot`.
- Vanished branch: only a moving reconcile drops its failed-push record.

`TestReconcileOrigin_OwnedElsewhere`:

- Beam and root subjects: the real owner reader's subject, way forward and summary line.
- Records branch moved on both sides: left unreplayed, never torn down.
- Ended and owned elsewhere: reads ended.
- Nil `OwnerOf` reads active; its error is the reconcile's error.
- No board origin head: no owner question.
- Entry classified only with a run record.
- Absent pair: judged from origin's board, refused without the option.
- Diverged board branch, judged only: `needs_replay`, absent from the summary.
- Board replay: sets aside an ended entry's status.
- Dirty board checkout: stops every entry.
- Prime records changed on both sides: stops every entry.

`TestPush_BoardReplay`:

- Rejected detached records push: replayed and pushed.
- Prime records push after this machine's Finalize: the landing's commits stay.
- Board push over an unrelated origin entry: the entries merge.
- Board push under a held board lock: deferred record.
- Parked push of a branch gone on origin (not ended, ended before, ended during backoff, origin restored): never recreated.
- Landing commit past origin: records held until the run is done.
- Records or code branch of an ended entry deleted on origin: tracking ref pruned.

The moved rows assert no failed-push mail lines, and the prime records way forward is no longer compared exactly.

### Kept in `fabricengine`, and the rule each alone guards

`TestFailedPushRecord`:

- Mail once; mail again after an unposted notice; a notifier error still writes the record.
- Clearing twice is harmless; listing order and an absent directory; unknown keys survive an update.
- The anchored way forwards and the invalid-marker fallback: the anchor read from disk.
- The two pull-stop rows (dirty and conflicting records): their repair lines and directories.

Push lock, reads and pusher:

- `TestDescribePushLockHolder` rows `NoRecord` and `Corrupt`: an absent or undecodable holder file.
- `TestCoalesceFlagged_*`, `TestHoldPushLock_*`: the flag files and holder record on disk.
- `TestRefusedPushStands` code-branch row: a pair's code branch is read beside its records branch.
- `TestRunCommitsAhead` rows: a pruned tracking ref, an unset upstream and the held ceiling.
  The added `PairRecordsWithAnUnpushedCommitReadsAhead` guards that an unpushed records commit in a real pair reads ahead.
- `TestTipsOnOrigin` rows: a held tip, and a pruned code ref reading held.
  The added `CodeBranchWithAnUnpushedCommitReadsNotOnOrigin` guards that an unpushed code commit reads as not on origin.
- `TestCoalescePushBothAt_AdvancesBothSidesAndLeavesNoWarpRootLock`: both sides advance, and it now pins the printed `mutations` JSON.
- `TestOriginRunReads`: origin's fetched tip, the status bytes as stored, and no network call for a fetched branch.
- `TestOriginCodeTip`: the tip, its time and whether origin's code branch holds it.

`TestPushFailureClasses`, against a real origin:

- Write-lock deferral; a lost race landing on retry; an anchor stop.
- An outlasting rejection with nothing lacking, and a same-named branch on origin with no upstream.
- Missing records fetch refspec; a failed judgment fetch.
- Protected-branch text; unreachable origin.
- A rewind read from the reflog; the prime code branch skipping that check.

Pair push:

- `TestPushPairAnchored_*`, `TestPushLock_*`, `TestRejectedCodePush_*`: push order, exact mutations, holds, ceilings, deferrals, owner guard, locks and refusing to reset another machine's commit.

Reconcile:

- `TestReconcileOrigin_Judge`: fetch only moved heads; remote-refs locks held and freed; rewind read from the reflog, also after a moving reconcile; divergence below an earlier tracking value; unreachable retry; failed fetch; run-scope branch set.
- `TestReconcileOrigin_Moves`: exact fast-forward mutations; dirtiness checked live; anchor stop; live pair; parent lock; replay conflict; held weft and push locks; the bounded push-lock wait; busy write locks.

Also adjusted: `TestBoltReplayers` writes its own run record, and the rejected-takeover test registers the board replay itself.

### Deleted from `fabricengine`, and what still holds each

`wayforward_test.go` and the `WayForward_*` rows of `TestFailedPushRecord`:

- Most rows, `ThePrimesCodeBranchIsPushedByGit` and `ABeamParentIsPushedByThePairPush` included, are held by the core `TestFailedPushWayForward`.
- The code, records, prime-records and board transport rows are held by the deferred rows and the prime code transport row.
- The records, board and prime-code auth rows are held by the code auth row.
- The prime-records and board not-fast-forward rows are held by the records not-fast-forward and board deferred rows.
- `RecordsWithNoCodeWorktree` is dropped as guarding no rule of its own.
- The anchored not-fast-forward and rewound rows, and the anchor-stopped pair stop, are held by core rows and the reconcile's `anchor_stopped` row.

Other failed-push, lock and read tests:

- `DeferredWritesTheRecordAndNeverMails`, the runs-union test, `OwedByListsTheRunsOwedClassesNewestFirst` and four `TestRefusedPushStands` rows: `TestMergeFailedPush` and `TestFailedPushFilters`.
- `NoticeTags_*`: the pair code, records and prime code rows are held by `TestMergeFailedPush`.
  `RecordsBranchWithNoPairedCodeWorktreeHasNoRun` and `BoltBranchHasNoRun` have no successor, so those two notices are untested.
- The `StopWayForward_*` rows: the rewritten code branch, prime records anchor stop and dirty records rows moved to the core `TestFailedPushWayForward`, each guarding its state's repair line and directory.
  The pair records anchor stop is held as described above.
- `TestDescribePushLockHolder` rows `LiveHolder`, `DeadHolder`, `EmptyObject`: the core test of the same name.
- Other `TestRunCommitsAhead` and `TestTipsOnOrigin` rows: `TestRunAhead`.
- Decoded-state, unknown-key and machine assertions of the origin reads: `TestStatusCodec`, shed's parser tests and `TestInstallRequiredSeams`.

Push tests (besides those moved above):

- "A remote that keeps declining": `TestPushSide` and the outlasting-rejection row.
- `OwedUnrecorded` variants of the prime owed rows: the teardown-lock and deferred rows.
- Commit under a held write lock: the held-write-lock deferral row.
- Outlasting rejection on the records and board sides, the no-named-reason failure and both prime code record tests: `TestPushSide` and `TestFailedPushWayForward`.
- `AWeftReplayMeetingABothSidesStatusChangeWritesANotFastForwardRecordAndMails`: `TestPushPairAnchored_PrimeDivergedWeftRemote_ReturnsErrPushRejected` holds the conflicting path and `TestPushSide` the stop without retry.
  Its mail is no longer asserted.
- `ACodeRejectionWhoseRetryIsRefusedForAuthIsNotRetriedAgain`: the `AuthRefusedRetryStopsAtOnce` row of `TestPushSide`.
- `RepeatedAuthRefusalsShareOneRecordAndOneMailAndALandedPushRemovesIt`: `FirstFailureMailsOnceAndLaterOnesOnlyUpdate`, `RefusingRecordsRemoteWithholdsTheCodeSide` and the kept write-lock deferral row.
- Never-pushed and detached transport rows, and a never-pushed push landing on retry: `TestPushSide` and the kept pair-push rows.
- A rewind settled by a plain push: the reset case.
- The outlasting-rejection case no longer asserts its mail.

Reconcile tests:

- `TestReconcileOrigin_Ended` whole: moved as above; busy, other-error and judge-only teardown rows, and copying of a teardown report, are held by `TestEndedTeardowns`.
- Diverged, rewritten and gone code branches, and `classifyEntry` precedence: `TestOriginJudge`, `TestClassifyEntries` and the way-forward tests.
- Unmoved origin, further rewound cases, a rewind settled to level, judge-only refs and a non-repository origin: core fetch and judge rows, the kept rewind rows and the lock-release row.
- A rewritten branch read from a real reflog is held by `TestReconcileOrigin_Snapshot`.
  No `fabricengine` reconcile test checks the cleanup re-entry text or that a non-repository origin is not retried.
- Dirty way-forward lines, run-scope parent, move record, held prime lock and write-lock bound: core rows, `TestMoveVerdict`, `TestInstallRequiredSeams` and the held-lock rows.
  The move record's way-forward text is still asserted by the anchor-stop row of `TestReconcileOrigin_Moves`.
- Entry assertions of the `TestReconcileOrigin_Moves` rows: `TestClassifyEntries`.

## To check by hand

These were flagged in review; changes were made for each, so confirm they hold.

- `internal/boardengine`'s new push and reconcile tests: that they do not restate support another test package already has.
- Those same tests: that they run the real `pairteardown` seams and owner reader, with no scripted stand-ins.
- The push assertion support those tests use: that no shared kit asserts on the code under test.
- The way forward of a stopped branch: that every state has a test row.
- Engine reads that lost tests (rewound reflog, move record, teardown error, ancestry reads): that each is still held.
- The unreachable-origin retry rows in `TestPushSide`: that they would fail if a wait were wrong.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
