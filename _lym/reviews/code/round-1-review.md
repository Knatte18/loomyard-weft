---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    location: internal/fabriccore/pull_test.go
    summary: "Fabric's test code grows by a net 330 lines (fabricengine tests +417/-1385, fabriccore tests +1298/-0, plus +68 in fabriccli), while the added entry on test cuts and its acceptance criterion require this part to shrink it."
    fix: "Cut fabric's test code until `git diff --numstat 42dbd22ee6018b107339fca2881c9ffb8da5d901..HEAD` over the test files of internal/fabricengine, internal/fabriccore and internal/fabriccli is clearly net negative. Start in the new internal/fabriccore test files (pull_test.go, replay_test.go, reconcile_test.go, boltpull_test.go and their siblings): delete verdict rows and checkFlow rows that assert the same branch twice, and fold repeated setup. Then delete fabricengine tests whose rule a core row holds and that pin no engine read, error mapping, mutation entry or effect; keep the tier1 tests the plan cards name as staying. Every verb keeps a core row for each refusal, verdict, phase request and action order, including the rows F4 adds. List each deletion with the row that holds its rule in the commit message. Unverified: whether a net shrink is reachable without dropping a rule; if it is not, leave the rules covered and report the measured figures and the rows that block the cut."
    origin: lens:code-scope
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/fabricengine/pull.go#pullSteps.replay
    summary: "After a replay refused as dirty, the weft's dirty paths are now read after the push lock and the weft write lock are released; the base read them under both."
    fix: "In pullSteps.replay (internal/fabricengine/pull.go), do not release the locks lockWeftForReplay took when replayWeft returns ErrReplayDirty (errors.Is): store the release function on pullSteps instead of running it. In pullSteps.readWeftDirty, call the stored release after weftDirtyPaths returns and clear it. In Fabric.runPull, also run a still-stored release after runRule returns, so no path leaks the locks. Release at once on every other replay result, as now. The core rule needs no change, since it asks FieldWeftDirty directly after an OutcomeReplayDirty."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/fabricengine/pushclassified.go:159
    summary: "pushClassified stops the retry loop itself, with a wrapper that fakes further retries and swaps BackoffSleep for a no-op, so the core rule keeps listing retries that never run and each is logged as `rejected push retried`; D3 says the core alone decides when the loop stops."
    fix: "Give the refusal an outcome class and let the core end the push. In internal/fabriccore/pushside.go, declare an OutcomeClass for a step refused over an unsupplied seam, and in judgeRetry end it as OutcomeTakeover ends, with returnOutcome(snapshot.Outcomes, last). In outcomeClassOf (internal/fabricengine/executor.go), map an error that errors.As finds to be a *fabriccore.Refusal to that class. In pushClassified, delete the `unsupplied` variable, the retry wrapper, the BackoffSleep swap and the early `return unsupplied`, and pass retryRecords to job.run unchanged; the PushVerdictReturn path then returns the action's own error with no failed-push record. Add one row to the existing core push-rule table for the new class, and in ARejectedBoltPushReturnsTheRefusalWithNoFailedPushRecord (internal/shedengine/replayfinalize_integration_test.go) fail on any BackoffSleep call. Unverified: that the extended test fails once the new class is removed, and that no other rule reading outcomes of a runner that can return a refusal treats OutcomeFailed differently from the new class."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/fabriccore/reconcile_test.go
    summary: "The tier0 tables miss many verdict and failure branches of the recast verbs (reconcile pair results, pull read errors and reflog stages, the hub pull's beam-list error), although the acceptance criteria ask a core table to cover each moved verb's verdicts."
    fix: "Add compact rows to the existing tables, with no new test function. In TestReconcileSweepFlow's verdicts (reconcile_test.go) cover the successful recreate detail (`existed` and `adopted from <remote>`), both `stale-removal skipped:` branches, `record the anchor:` (NamesError, TreeAnchorError, failed marker commit), `read the recorded anchor:`, `re-point junction: load fabric config:`, `adopt raw warp worktree:`, `resolve weft repo root:` and `restore weft lock directory:`. In pull_test.go's verdicts cover OpeningErr, StopsErr, BranchErr, DirtyErr, EndedErr, PrimeErr, WarpBranchErr and UnreachedErr, as one loop over (setter, expected outcome) pairs. In boltpull_test.go's HubPullRule rows add BeamsErr ending the flow. Keep the rows short, since the same files count toward F1."
    origin: lens:code-tests
  - id: F5
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-run-fsm.md:78
    summary: "The background still says TestReturnToPreviousTransition in internal/fabricengine holds its rule, but the diff moved that test to internal/shedengine."
    fix: "In pattern/PATTERN-run-fsm.md at lines 78-79, reword the `Held by` sentence to name TestOriginCodeTip in internal/fabricengine, TestReturnToPreviousTransition in internal/shedengine and TestSettleCodeTip in internal/battencli."
    origin: lens:code-affected-set
  - id: F6
    severity: LOW
    class: design
    location: internal/fabricengine/pull.go#Fabric.runPull
    summary: "The `weft pull failed, continuing to warp` warning is now logged after the whole code side has run, where the base logged it before; a run killed in the code side logs nothing about the records failure."
    fix: "In pullSteps.read (internal/fabricengine/pull.go), at the FieldWarpFetch case and before readWarpFetch, take fabriccore.PullVerdict(*snapshot).WeftWarned and, when non-nil, emit the same logger.Warn line with the same keys. Delete the `outcome.WeftWarned` log from runPull. FieldWarpFetch is asked once, directly after the records side goes on, so the line is emitted once and in the base's order."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: consistency
    location: internal/heddleengine/boltreplay_integration_test.go:103
    summary: "The heddle replay rows moved to TestBoltReplayOfHeddleEntries drop base assertions (upstream under HEAD, the lost finding's entry and field), and the range's Loosened-Check trailer names only TestBoltReplayByEntry."
    fix: "In EntriesChangedOnEachSideReplayByEntryWithNoConflict, make the origin write with originStoreCommit (same file), keep its returned tip and assert gitkit.IsAncestor(t, board, upstream, \"HEAD\"). In AFieldChangedOnBothSidesKeepsOriginsValueAndTagsTheOriginalUnderTheReplayer, capture the log with internal/testkit/logcapture and assert the lines name `entry=x` and `field=text`; the capture replaces the process logger, so drop t.Parallel where that requires it and say so in a comment. Unverified: that the added assertions fail once the replayer is broken."
    origin: handler
  - id: F8
    severity: LOW
    class: consistency
    location: internal/fabricengine/boltreplay_test.go:181
    summary: "The scan that keeps ended-set readers free of board file names was extended for pull.go but not for the Bolt pull's new readers in bolt.go."
    fix: "In the `readers` map of the subtest `The ended-set and owner readers and the replay log name no board file`, add `boltPullSteps.readEndedCandidates`, `boltPullSteps.read` and `boltPullSteps.replay` to the bolt.go entry. Unverified: that boardNameFindings reports nothing for those functions as they stand."
    origin: lens:code-affected-set
  - id: F9
    severity: NIT
    class: consistency
    location: internal/fabricengine/reconcile_stale_removal_test.go:173
    summary: "A test doc comment says applyStaleRemoval must not set the action or the removed detail, which that function no longer does."
    fix: "Reword the comment of TestReconcile_RefusedStaleRemovalReportsNothing to say that Reconcile must not report stale_removed or a removed detail for a refused removal, and must keep the junction's exclude entry, naming no helper."
    origin: lens:code-affected-set
  - id: F10
    severity: NIT
    class: consistency
    location: internal/fabriccore/reconcile.go#ranAmong
    summary: "The package now has two copies of the same lookup of the first outcome of a kind, ranKind in pull.go and ranAmong in reconcile.go."
    fix: "Keep ranAmong's loop as the one implementation and make ranKind in internal/fabriccore/pull.go return ranAmong(snapshot.Outcomes, kind), dropping its own IndexFunc body (and the `slices` import there only if nothing else in pull.go uses it)."
    origin: handler
---

### [BLOCKING] Fabric's test code grows instead of shrinking

**Location:** `internal/fabriccore/pull_test.go` and the other new `internal/fabriccore` test files.

**Issue:** The record's added entry "The restructure cuts fabric's test code" says each part shrinks it and that review raises a part whose test code grows or barely shrinks.
Measured with `git diff --numstat` over the range, `fabricengine` tests are +417/-1385 and `fabriccore` tests are +1298/-0, a net growth of 330 lines.
This is after tests moved out to `boardengine`, `shedengine`, `heddleengine` and `stencilsource`.

### [MEDIUM] Dirty paths are read outside the replay's locks

**Location:** `internal/fabricengine/pull.go`, `pullSteps.replay` and `pullSteps.readWeftDirty`.

**Issue:** The replay runner defers `release()`, so the locks are gone when the rule next asks `FieldWeftDirty`.
The removed `settleUnmovedWeft` called `weftDirtyPaths()` with its deferred release still pending.
A concurrent weft write in the gap can leave the stop naming no path, or other paths than those that refused the replay.
D3 asks for a re-read under the lock the verb holds at that step, and D5 for no change of behaviour.

### [MEDIUM] The engine decides when the push retry loop stops

**Location:** `internal/fabricengine/pushclassified.go:159-176`.

**Issue:** After a retry returns a seam refusal, the wrapper answers every later retry with the stored refusal and replaces `BackoffSleep` with a no-op.
`judgeRetry` in `internal/fabriccore/pushside.go` sees an `OutcomeFailed` and keeps listing waits and retries until the backoff is spent.
`pushJob.sleep` logs `rejected push retried` for rounds in which nothing is retried.
The one test passes a no-op `BackoffSleep` and counts nothing, so it stays green without the wrapper's short-circuit.

### [MEDIUM] Core tables leave verdict and failure branches unpinned

**Location:** `internal/fabriccore/reconcile_test.go`, `pull_test.go`, `boltpull_test.go`.

**Issue:** The gap is one of method, so it is filed once.
Many result texts `walkReconcilePair`'s helpers write have no row, and `pullRecordsVerdict` loops over six read errors of which only `SidesErr` has one.
No row or engine test sets the hub pull's `BeamsErr`, although `PullHub` promises the pulled sides beside that error.

### [MEDIUM] A pattern background names a moved test in its old package

**Location:** `pattern/PATTERN-run-fsm.md:78-79`.

**Issue:** It says `TestReturnToPreviousTransition` is in `internal/fabricengine`.
The diff deleted it there and recreated it in `internal/shedengine`.
The first acceptance criterion requires a pattern background naming a moved symbol to name its new home.

### [LOW] The warned-past records failure is logged late

**Location:** `internal/fabricengine/pull.go`, `Fabric.runPull`.

**Issue:** The warning now comes from the verdict after the flow ends, behind the code fetch, reset and re-anchor lines.
Card 7 asks for each warned-past records failure to be logged as before, and D5 for no change in what a verb writes.

### [LOW] Moved heddle rows assert less than at the base

**Location:** `internal/heddleengine/boltreplay_integration_test.go`, `TestBoltReplayOfHeddleEntries`.

**Issue:** The base rows asserted that the upstream commit is under HEAD and that the lost finding names entry `x` and field `text`.
Both are observable through the public pull and its log, and card 6 says moved rows assert the same board files, tags and logs.
The `Loosened-Check` trailer names `TestBoltReplayByEntry` only.

### [LOW] The board-name scan misses the Bolt pull's new readers

**Location:** `internal/fabricengine/boltreplay_test.go:176-182`.

**Issue:** For `bolt.go` the scan still lists only `Bolt.endedByOrigin` and `Bolt.logReplay`.
The Bolt pull's ended-set reads now live in `boltPullSteps` methods the scan does not cover.

### [NIT] Stale test doc comment

**Location:** `internal/fabricengine/reconcile_stale_removal_test.go:171-175`.

**Issue:** `applyStaleRemoval` now removes one junction and strips its exclude entry; the action and detail come from the core.

### [NIT] Two copies of one outcome lookup

**Location:** `internal/fabriccore/pull.go` (`ranKind`) and `internal/fabriccore/reconcile.go` (`ranAmong`).

**Issue:** Both return the first outcome of an action kind and whether one ran.

## Rejected

- The Landlock probe edit under `docs/research/platform` as unrequested scope (code-scope 2): reverting it would restore a bare system-temp directory that `PATTERN-lym-files` forbids, and the constraint wins; the commit message states the failing scan.
- No engine test of the empty-origin binding read (code-tests F4): card 11 names the deletion of `TestReconcile_NoWarpOriginIsSkipped`, and a finding against the answer key is not raised.
- No row for the rewind's write error and the engine's two wrappings (code-tests F6): the error texts are carried over unchanged, so no behaviour is added, and new fabric rows work against F1.
- No test of a failed reset in the fast-forward (code-tests F8): returning the reset's error is unchanged behaviour that the diff re-expresses.
- No test of the push refusal's stopped loop (code-tests F7) and the repeated retry log (code-correctness 3): both are folded into F3.
- The board-name scan gap as a coverage finding (code-tests F5): the same defect as F8.
- The Bolt pull reading the records namespace a second time, after `fetchForPull` already refused over it (handler): the answer is cached, so no further git process starts, and card 8 prescribes both the rule's first read and the handed-in fetch failure.
