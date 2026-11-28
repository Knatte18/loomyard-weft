---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/02-teardown-child-rule.md:107
    summary: "OwedTagPushes ends with an empty answer on a ReadFailure of origin's tags, so runRule returns a nil error and SettleGonePairTeardown and deleteLeftoverUnderLock (card 5's RemoteWarpDelete) cannot tell an unread origin from nothing owed; card 5 then goes on to the landed reread and the origin delete the owed push exists to precede."
    fix: "In card 2's Engine paragraph, replace the sentence on SettleGonePairTeardown and deleteLeftoverUnderLock with: each caller reads the returned snapshot's ReadFailures after runRule, and a ReadFailure of FieldArchiveTags returns, as today, the error `archiving the pair's records before teardown failed: push the archive tags of <slug> that only <dir> holds: list the archive tags on origin: <detail>` wrapping ErrArchiveFailed; SettleGonePairTeardown keeps the pending record and deleteLeftoverUnderLock sets entry.Error to that text and deletes nothing. In card 5's Intent (line 46), after `a failed push filling Error`, add: a ReadFailure of origin's tags fills Error with the same text and lists no landed reread and no delete. Add a row for it to card 5's TestRemoteWarpSweep and to card 2's TestTeardownChild (the settle's composition), and state in card 2 that TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair or a TestTeardownChild row holds the settle's ending."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/02-teardown-child-rule.md:81
    summary: "Card 2 says a non-transport read failure ends the run with its error, but names no mapping back to today's outcome: today every failure of the archive's reads (an auth-refused ls-remote, a failed fetch, an ancestry read, heldCeiling, the namespace read) wraps ErrArchiveFailed, is named as the archive step with its way forward and keeps the pending record, while runRule returns a fieldReadError whose text gains a `read <field> of the <store> store:` prefix."
    fix: "In card 2's Facts paragraph, replace `any other read failure ends the run with its error` with: the reader wraps each read's error in today's text (for example `push archive tag <tag> to origin: read the tip of weft branch <branch> there: <err>`, `fetch the tip <sha> of weft branch <branch> from origin: <err>`, `compare the local and origin tips of weft branch <branch>: <err>`), and runRemoteTeardown unwraps the fieldReadError runRule returns and sets it as the outcome's archive error wrapping ErrArchiveFailed, so FailedTeardownSteps names the archive of its records with recordsArchiveWayForward's way forward (the discard's step for a discard job) and keepFailedTeardown keeps the record, as today. State that a ReadFailure's Detail carries the same wrapped text, so TeardownResult's archive error for a transport failure is today's text too. Add TestTeardownResult rows for a transport ReadFailure's text and state which engine test pins the unwrap of a non-transport read error (the seam test TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock can gain a row that breaks origin as mustBreakOrigin does and asserts the error names the tag and wraps ErrArchiveFailed, which TestArchiveWeftTip_UnreachableOriginErrors holds today)."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/03-remove-rule.md:83
    summary: "Removal lists the ActionCommit of the pending records and the ActionTag at the local records tip in one list, with that tip read under the lock before the commit, so the archive tag and RemovalJob's WeftTip would sit on the pre-commit tip; today tagWeftTipForArchive reads the tip after commitPendingRecords, so the tag carries the committed records (remove.go:221-247)."
    fix: "In card 3's Action list paragraph, state that the list ends after the ActionCommit, with a Reread of FieldLocalRefs for the records store, and that the next answer tags the post-commit local records tip (or heldCeiling of the records hold when one is held, as tagWeftTipForArchive does) and puts that tip in RemovalJob's WeftTip. Add a TestRemoval row in which the commit's outcome is done and the reread tip differs from the first read, asserting the tag's SHA and the job's WeftTip are the reread tip, and make TestRemove_Snapshot assert, on a pair holding an uncommitted record, that the origin archive tag points at the post-commit tip and that exactly one archive tag exists on origin and locally (the assertion of the deleted TestRemove_PendingRecordsAreCommittedAndArchivedOnce)."
  - id: F4
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/04-cleanup-rule.md:55
    summary: "Cards 2 to 5 have rules fill result fields that neither an Answer nor an Outcome can carry: CleanupOrphan and RemoteWarpDelete return only an Answer yet are said to set Skipped, SkippedReason, Reason and Error, with no result function among their targets; TeardownResult copies delete results that runners keep in engine state, which no Snapshot field holds; and Outcome.Detail is the refusal's Error() text (`refusing to <what>: <check> check failed for <target>: <reason>`, destroy.go:71-73), not the bare Reason today's CodeBranchKeptReason, entry.Error and the `kept: with local branches left out` text use."
    fix: "State the channel in each card without new targets. Card 2: the runners of the two origin deletes record their kept result (the records branch's entry fields, the task delete's deleted flag, kept reason and failed flag) into the job's TeardownSide through the reader on a Reread of FieldTeardownOrigin that the rule's answer names after each delete, and TeardownResult copies those side fields. Card 3: the task-branch delete's runner keeps deleteWarpBranch's (deleted, keptReason) and the reader fills them into RemoveFacts on the reread the rule names, so RemovalResult copies the reason, never parsing Outcome.Detail; RemovalResult's steps read the rereads the card already names. Card 4: CleanupFacts holds each candidate's lock answer, rereads and runner-kept results, and CleanupEntries builds the candidate's entry (Skipped, SkippedReason, Error, ArchiveTag, OriginArchiveTag and the remote fields) from them. Card 5: RemoteWarpFacts holds the same per candidate, and RemoteWarpEntries builds each entry's Reason and Error from them, the refusal's Reason and the lease text included. Add TestTeardownResult, TestRemoval, TestCleanupSweep and TestRemoteWarpSweep rows that set a runner-kept refusal reason and assert the entry text equals it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/02-teardown-child-rule.md:38
    summary: "Card 2 deletes weftArchive and edits remoteOutcome, whose archive field has that type, while removePair (remove.go:373) and cleanupOrphan (cleanup.go:284) read out.archive.localTag and out.archive.originTag; card 2 lists neither caller and cards 3 and 4 change them only later, so card 2's gate fails unless remoteOutcome keeps those fields."
    fix: "In card 2's Intent, state that remoteOutcome keeps the tag fields its callers read, as an unnamed struct field `archive struct{ localTag, originTag string }` (or two string fields with the callers' reads unchanged), filled from TeardownResult's tags, so removePair and cleanupOrphan build unchanged after card 2 and cards 3 and 4 replace those reads when they move their verbs."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/02-teardown-child-rule.md:78
    summary: "Card 2 reads both ancestry answers in FieldTeardownOrigin before the branch push, but today archiveWeftTip reads whether origin holds the tip only for a removal (pushBranch) and reads whether origin's tip is behind only after the push, skipping it when a landed push left origin at the local tip (archive.go:129-167); so a removal whose push lands and a cleanup start more git processes than today, against D2, while the card claims none does."
    fix: "In card 2's Facts paragraph, state that the reader reads whether origin holds the tip only for a removal job, and that whether origin's tip is behind the local tip is read in a further phase the rule asks for after the branch push's outcome, only when origin's tip still differs from the local tip (for a cleanup, at once when origin's tip differs). Add a TestTeardownChild row asserting no ancestry phase is asked once the branch push landed, and have the seam test assert the phases read for that path."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/01-teardown-job-core.md:85
    summary: "The wording that moves into internal/fabriccore needs names that live only in internal/fabricengine and no card moves: originRemoteName (destroy.go:37), used by withArchiveTagPush's hand push and by the kept-on-origin note; teardownLockHeldReason and cleanupSweepRerun (cleanup.go:195-200), used by the skip reasons cards 4 and 5 give their rules; the core cannot import the engine, so the implementer must repeat the literals, which PATTERN-code-conventions forbids."
    fix: "In card 1's Intent, state that ArchiveTagPush carries the remote's name beside the directory, tag and destination, filled by archiveTagPushOf from originRemoteName, and that TeardownFacts carries the same name for the kept-on-origin note (card 2). In cards 4 and 5, state that the rule answers a busy lock with a verdict and the engine fills the reason from teardownLockHeldReason, which stays in cleanup.go, so no engine constant is repeated in the core."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/03-remove-rule.md:85
    summary: "Card 3 makes only a destructive refusal of the local task-branch delete a no-failure, but today deleteWarpBranch turns every failure, a failed BranchExists or a failed branch delete included, into a kept reason and the removal goes on to hand off the job (remove.go:554-579); under the card's rule that a list ending on a failed action returns the runner's error, such a failure would fail Remove and skip the seam call."
    fix: "Replace card 3's sentence with: every outcome of the task branch's delete other than done is no failure; its runner returns nil with deleteWarpBranch's kept reason kept for RemovalResult (see F4), and the list goes on to the seam call, as today. Add a TestRemoval row for a non-refusal failure that still lists the seam call."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/03-remove-rule.md:72
    summary: "Card 3 reshapes pairState and inspectPair into PairFacts, deletes branchPartRemains and edits refuseWhenNothingRemains and refusePrimeSlug, but names none of their other callers: Topology.PairParts reads five pairState fields (pairparts.go:17-29), SettleGonePairTeardown calls inspectPair and relies on refuseWhenNothingRemains' ErrPairNotFound (pendingteardown.go:101-108), and RemoveStrayTaskPath calls refusePrimeSlug for the same refusal (destroy.go:1407-1409)."
    fix: "In card 3's Intent, state that pairState keeps its fields and inspectPair, refuseWhenNothingRemains and refusePrimeSlug keep their signatures, returned errors and texts for PairParts, SettleGonePairTeardown and RemoveStrayTaskPath, the reader building PairFacts from pairState; or, if the card changes any of them, list those three callers under Edit and say what each keeps."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-teardown-lock-rule.md:27
    summary: "DetachedPushSkip must answer the pause skip before the teardown lock is tried, yet DetachedPushFacts holds only whether the shared lock was won, so a call made before the try reads a set slug with an unwon lock as a removal holding the lock; the card names neither the call points nor an unread state."
    fix: "In card 9's Intent, state that DetachedPushFacts records whether the lock was tried as well as won and whether the worktree paths were read, that the engine calls DetachedPushSkip after each read (the pause, then the lock try, then the paths), and that the rule skips for the lock only once the lock was tried; add TestTeardownLockRules rows for facts read up to each point."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/03-remove-rule.md:106
    summary: "Two of card 3's holder claims are false: TestGate_SlugValidation runs destroy.go's checkPathRequest containment over a slugSpec (destroy_test.go:171-203) and never calls Remove, so once TestRemove_RefusesReservedSlugsAndLeavesThemOnDisk goes no test shows Remove returning ErrInvalidSlug for `_lym`, `.lym` or the weft prime's name; and TestRemove_StatusFailureNamesPathAndCommandOnce fails the sibling's probe on a non-checkout directory, so the task side's `check warp worktree status` failure that TestRemove_WarpStatusProbeFailurePushesNoTag pins, with its sibling left standing, loses its holder."
    fix: "In card 3's Tests paragraph, name TestValidateWorktreeSlug as the holder of the slug rule and give TestRemove_Snapshot a row that calls Remove on a reserved slug and asserts errors.Is ErrInvalidSlug and the directory and its file still on disk; give TestRemove_StatusFailureNamesPathAndCommandOnce a row whose task worktree's .git names a missing gitdir and that asserts the `check warp worktree status` text, no archive tag and the sibling worktree standing; correct the deleted-tests line to name those holders."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/03-remove-rule.md:77
    summary: "RemoveRefusalKind lists prime, not found, merge in progress, task dirty and sibling dirty, so the refusal a ReadFailure of the origin read produces has no kind for the engine's kind-to-error mapping, while today refuseWhenNothingRemains returns the raw lookup error (remove.go:526-529)."
    fix: "Add an origin-unread kind to card 3's list of RemoveRefusalKind values, mapped by the engine to the read's own error text, and a TestRefuseRemoval row for it."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-cleanup-rule.md:50
    summary: "Card 4 moves primaryWeftBranch's rule and text into the core, but its two callers in the destructive gate, resolvePairWeftBranch and resolveManagedBranch (destroy.go:833-868), embed its error and fail closed on it, and the card does not say the engine wrapper keeps that contract."
    fix: "In card 4's Intent, state that primaryWeftBranch stays the engine's wrapper with its signature and error texts, reading PrimaryWeftFacts and calling PrimaryWeftBranch, so destroy.go's resolvePairWeftBranch and resolveManagedBranch keep their refusals unchanged and destroy.go gains no rule."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/07-owner-archive-rule.md:20
    summary: "Card 7's Intent deletes TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag, but its Delete list does not name it."
    fix: "Add `internal/fabricengine_test#TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag` to card 7's Delete list (the overlay check over this fix, combined with F15's, reported no new finding)."
  - id: F15
    severity: LOW
    class: scope
    origin: lens:affected-set
    location: _lym/plan/02-teardown-child-rule.md:124
    summary: "Comments name the symbols cards 1 and 2 delete or move, and only prune.go's is updated: the doc of wantArchiveTag (pairbranch_archive_integration_test.go:24) and two comments of TestRemove_ReusesSameTipArchiveTag (remove_archive_integration_test.go:81 and 96) name archiveWeftTip, and the file headers of archive_integration_test.go (line 1), archive.go (lines 1-4) and remoteteardown.go (line 7, the file holds the job) describe what moves out."
    fix: "Add `internal/fabricengine_test#wantArchiveTag` and `internal/fabricengine_test#TestRemove_ReusesSameTipArchiveTag` to card 2's Edit list, their comments naming the teardown child's archive instead (the overlay check reported no new finding). The three file headers sit outside any member span, and their self glyphs cannot join cards 1 and 2, which list members of those files, under redundant-file-target: state in card 2 that the headers of archive_integration_test.go and archive.go and, in card 1, of remoteteardown.go are rewritten by the card that edits those files' members, or file a follow-up card after the last begun batch with the three file self glyphs."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/03-remove-rule.md:91
    summary: "Card 3 lists the refill check's ErrStrayPathKept among the runners whose error ends the list, yet also says the engine runs the refill check after the rule ends; today the stray error ends nothing and is returned after the task-branch delete and the hand-off (remove.go:298-305 and 350-392)."
    fix: "In card 3's Action list paragraph, drop the refill check from the list-ending runners and state that the engine keeps strayErr and returns it after the job is handed, as today."
  - id: F17
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/02-teardown-child-rule.md:104
    summary: "The records delete runner's failed records-root lookup can occur only when RecordsRepoRoot succeeds for the reader's store map and then fails in the same process, and no named input or test drives the runner to it; TestTeardownResult only sets the field."
    fix: "In card 2, name it a fail-loud wiring guard the reader's earlier lookup rules out, per refusal-spec.md, keeping today's records-root text, or name the input and the engine test that reach it."
  - id: F18
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-remote-leftover-rule.md:29
    summary: "Card 8's verdict over partial facts names the next fact to read, but WeftLeftoverFacts' ancestry answers are booleans with no unread state and the card creates nothing that names a fact, so TestRemoteLeftover's per-step rows cannot be built as described."
    fix: "In card 8's Intent, state that each fact read only on demand is held with whether it was read (a pointer or a read flag), and that WeftLeftoverVerdict carries the next fact as a field of a type the card defines in remoteleftover.go beside the verdict; or drop the partial-facts shape and state that the engine reads in today's order and calls JudgeWeftLeftover once with every fact that path reads."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/02-teardown-child-rule.md:117
    summary: "Card 2 says TestRemove_LeasedWeftDelete's other rows are held by TestTeardownChild and TestTeardownResult, but its OriginMovedBeforeTheDeleteKeepsItsBranchAndReportsKept and OriginOnlyBranchThatMovedIsKeptAndReported rows pin a lease rejected over git after origin moved, which no core row can show; the git-side holders are TestCleanup_ApplyArchivesEachOrphanBeforeDeleting's OriginMovedBeforeTheDeleteKeepsItsBranch row and the child seam test's hook row, which run the same deleteWeftBranchOnRemote."
    fix: "In card 2's Tests paragraph, name TestCleanup_ApplyArchivesEachOrphanBeforeDeleting's OriginMovedBeforeTheDeleteKeepsItsBranch row and TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock's removeBeforeWeftDeleteHook row as the holders of the moved-origin rows, and state that the seam test keeps that row."
---

## Findings

### [BLOCKING] A failed read of origin's archive tags reads as nothing owed at two callers

**Location:** `_lym/plan/02-teardown-child-rule.md:107`, with card 5's composition at `_lym/plan/05-cleanup-remote-warp-rule.md:46`.

**Issue:** `runRule` records a transport failure of a read as a `ReadFailure` and returns a nil error once the rule's answer holds nothing (`internal/fabricengine/executor.go:125-131`, `:160-161`).
Card 2's `OwedTagPushes` ends "with no further action" on that `ReadFailure`, which is the same empty answer as nothing owed.
`SettleGonePairTeardown` and `deleteLeftoverUnderLock` run the rule through `runRule`, and card 2 names no check of the snapshot's read failures.
Card 5's `RemoteWarpDelete` composes the rule and then lists the landed reread and the origin delete.
So a sweep whose tag read failed can delete origin's branch while a local tag is the tip's only copy.
Today the tag read's failure returns an `ErrArchiveFailed` error (`internal/fabricengine/archive.go:299-302`).
The settle then keeps its record (`pendingteardown.go:111-113`), and the sweep fills `Error` and deletes nothing (`cleanupremotewarp.go:172-175`).

### [BLOCKING] Non-transport read failures of the child have no mapping to today's archive error

**Location:** `_lym/plan/02-teardown-child-rule.md:81`

**Issue:** Today every read of `archiveWeftTip` that fails is returned wrapped in `ErrArchiveFailed`, each in its own text (`archive.go:88-169`):

- the records root;
- `heldCeiling`;
- `resolveArchiveTip`'s ls-remote and fetch;
- `remoteHeadTip`;
- the fetch by SHA;
- both ancestry reads;
- the namespace read.

`failedRemoteSteps` then names "the archive of its records" with the re-run and the hand push, and `keepFailedTeardown` keeps the record.
An auth refusal is no transport failure (`gitexec/transport.go:114-135`), and neither is an ancestry read or a namespace read.
Card 2 says only that such a failure "ends the run with its error".
`runRule` returns that error as a `fieldReadError`, whose text opens `read <field> of the <store> store:` (`executor.go:31-34`).
So the plan leaves the error text, the `ErrArchiveFailed` wrap, the failed step, its way forward and the pending record undecided for these paths, against D5.

### [BLOCKING] The archive tag would sit on the tip read before the pending records' commit

**Location:** `_lym/plan/03-remove-rule.md:83`

**Issue:** `Removal` lists the `ActionCommit` of the record pathspec and the `ActionTag` at "the local records tip" in one list.
The card reads that tip among the under-lock facts, before the commit runs.
An action's `SHA` is fixed when the list is made, and `runRule` reads nothing between two actions of one list.
So the tag and `RemovalJob`'s `WeftTip` would name the pre-commit tip, and the pushed archive would miss the records the commit just made.
Today `tagWeftTipForArchive` reads the tip after `commitPendingRecords` (`remove.go:221-247`).
`TestRemove_PendingRecordsAreCommittedAndArchivedOnce`, which card 3 deletes, asserted the post-commit tip and exactly one tag (`remove_archive_integration_test.go:186-205`).
D3 asks that every mid-flow re-read become a boundary, and the card names none here.

### [BLOCKING] Rules are asked to fill result fields that no answer or snapshot field carries

**Location:** `_lym/plan/04-cleanup-rule.md:55`, recurring in cards 2, 3 and 5.

**Issue:** An `Answer` holds a refusal, a phase request or an action list.
An `Outcome` holds the action, its class and `Detail`, the error's text (`fabriccore/answer.go:22-33`, `fabriccore/action.go:82-87`).

- **Cards 4 and 5.** `CleanupOrphan` and `RemoteWarpDelete` return only an `Answer`, yet each card says the rule sets `Skipped`, `SkippedReason`, `Reason` or `Error`. Neither card lists a target that builds the entry.
- **Card 2.** `TeardownResult(snapshot)` "copies each origin delete's result as its runner kept it". A runner sees only its action, and no `Snapshot` field holds what it kept.
- **Card 3.** The rule "records [the refusal's] reason as `CodeBranchKeptReason`". `Detail` is `destructiveRefusal.Error()`, which reads `refusing to <what>: <check> check failed for <target>: <reason>` (`destroy.go:71-73`). Today the field holds the bare `Reason` (`remove.go:575-577`).

The sweep's texts follow the same shape (`cleanupremotewarp.go:186-211`).
As written, the cards cannot be built on the types with the targets they list without inventing a channel.
The fix states one, using fields of the structs the cards already create.

### [MEDIUM] Card 2 deletes the type two later-moved callers still read

**Location:** `_lym/plan/02-teardown-child-rule.md:38`

**Issue:** `remoteOutcome.archive` is a `weftArchive` (`remoteteardown.go:89`).
`removePair` reads `out.archive.localTag` and `out.archive.originTag` (`remove.go:373`), and `cleanupOrphan` reads the same fields (`cleanup.go:284`).
Card 2 deletes `weftArchive` without listing either caller.
Cards 3 and 4, which come later, are the ones that change them.
`remoteOutcome` is one of card 2's own Edit targets, so keeping the two tag fields there settles it without new targets.
The repo-invariants lens graded this BLOCKING and the affected-set lens MEDIUM.
It is MEDIUM here because an admissible fix exists inside card 2's own targets.

### [MEDIUM] Reading both ancestry answers up front adds git processes on two paths

**Location:** `_lym/plan/02-teardown-child-rule.md:78`

**Issue:** `archiveWeftTip` reads whether origin holds the local tip only when `pushBranch` is set, which means only for a removal (`archive.go:129-136`).
It reads whether origin's tip is behind the local tip only after the branch push, and only while origin's tip still differs from the local tip (`archive.go:145`, `:156-157`).
Card 2 puts "the two ancestry answers" in `TeardownSide` and fills them in `FieldTeardownOrigin` before any action.
Each answer is one `isAncestorOrEqual`, whose `cat-file -e` is a git process (`remoteleftover.go:316-325`).
So a removal whose branch push lands, and every cleanup whose origin tip differs, start more processes than today.
The card claims that "no path starts more git processes than today's code", and D2 requires it.

### [MEDIUM] Moved wording needs engine-only names that no card moves

**Location:** `_lym/plan/01-teardown-job-core.md:85`

**Issue:** `withArchiveTagPush`'s hand push spells `originRemoteName` (`remoteteardown.go:218`), and so does the kept-on-origin note (`remoteteardown.go:140`).
That constant lives in `internal/fabricengine/destroy.go:37`.
The skip reason cards 4 and 5 give to their rules comes from `teardownLockHeldReason` and `cleanupSweepRerun` (`cleanup.go:195-200`).
`internal/fabriccore` may import only the standard library and `internal/fabriclayout` (`leaf_enforcement_test.go:18-19`).
So the moved text must either repeat the literals, which breaks `PATTERN-code-conventions`' one-named-constant rule, or receive them as facts, which no card states.

### [MEDIUM] A non-refusal failure of the task-branch delete would now fail Remove

**Location:** `_lym/plan/03-remove-rule.md:85`

**Issue:** `deleteWarpBranch` turns a failed `BranchExists` and a failed delete into kept reasons, and the removal goes on (`remove.go:554-579`, `:307-310`).
Card 3 exempts only a destructive refusal.
Its own rule says a list that ends on a failed action returns that runner's error, so such a failure would end `Remove` with an error and skip the hand-off.

### [MEDIUM] Card 3's reshaped pair reads have callers outside the remove path

**Location:** `_lym/plan/03-remove-rule.md:72`

**Issue:** `PairParts` builds its result from `inspectPair`'s `pairState` fields (`pairparts.go:17-29`).
`SettleGonePairTeardown` calls `inspectPair` and `refuseWhenNothingRemains` and branches on `ErrPairNotFound` (`pendingteardown.go:101-108`).
`RemoveStrayTaskPath` calls `refusePrimeSlug` (`destroy.go:1407-1409`).
Card 3 edits all four of these symbols and deletes `branchPartRemains`, but names none of these callers or what each keeps.

### [MEDIUM] The detached push's skip rule cannot tell an untried lock from a held one

**Location:** `_lym/plan/09-teardown-lock-rule.md:27`

**Issue:** Today the pause check runs before the lock is tried, and the path check runs after the lock is won (`teardownlock.go:99-131`).
Card 9 keeps the engine reading "each fact just before it is needed", so the rule is asked before the lock is tried.
`DetachedPushFacts` holds only whether a slug is set and whether its lock was won.
A slug that is set with a lock not yet tried therefore reads as a removal holding the lock, and the rule skips wrongly.

### [MEDIUM] Two of card 3's named holders do not hold the deleted assertions

**Location:** `_lym/plan/03-remove-rule.md:106`

**Issue:** `TestGate_SlugValidation` calls `checkPathRequest` with a `slugSpec` and asserts a containment refusal (`destroy_test.go:171-203`); it never runs `Remove`.
`TestValidateWorktreeSlug` holds the slug rule itself (`slug_test.go:16-73`).
After the deletion, no test shows that `Remove` validates first and returns `ErrInvalidSlug` with the hub geometry untouched (`remove_reserved_integration_test.go:22-60`).
`TestRemove_StatusFailureNamesPathAndCommandOnce` fails the sibling's probe on a plain directory, with no task worktree (`remove_refusal_remedy_integration_test.go:145-176`).
The deleted `TestRemove_WarpStatusProbeFailurePushesNoTag` broke the task worktree's `.git` instead.
It asserted the `check warp worktree status` text, no tag and the sibling standing (`remove_refusal_remedy_integration_test.go:74-107`).

### [LOW] The origin-read refusal has no refusal kind

**Location:** `_lym/plan/03-remove-rule.md:77`

**Issue:** The card says a `ReadFailure` of the origin read refuses with the read's own error.
Its closed list of `RemoveRefusalKind` values has no kind for it, so the engine's kind-to-error mapping has no arm for this case.

### [LOW] primaryWeftBranch's gate callers are not named

**Location:** `_lym/plan/04-cleanup-rule.md:50`

**Issue:** `resolvePairWeftBranch` and `resolveManagedBranch` call `primaryWeftBranch`, embed its error text and refuse when it fails (`destroy.go:833-868`).
Card 4 edits it with no re-sign arrow but does not say that it stays the engine's wrapper with today's text for those callers.

### [LOW] Card 7 deletes a test its Delete list omits

**Location:** `_lym/plan/07-owner-archive-rule.md:20`

**Issue:** The Tests paragraph says `TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag` "is deleted" (`ownerarchive_integration_test.go:307-348`).
The card's Delete list holds only `ownerArchiveSlug`.

### [LOW] Comments and file headers still name what cards 1 and 2 delete or move

**Location:** `_lym/plan/02-teardown-child-rule.md:124`

**Issue:** `quarry resolve` puts `pairbranch_archive_integration_test.go:24` inside `wantArchiveTag`'s span (lines 24-27).
It puts `remove_archive_integration_test.go:81` and `:96` inside `TestRemove_ReusesSameTipArchiveTag`'s span (lines 81-114).
All three comments name `archiveWeftTip`.
The headers of `archive_integration_test.go`, which keeps `tagTargetAt` and `countKind`, and of `archive.go` describe the archive card 2 moves.
The header of `remoteteardown.go` says the file holds the job that card 1 moves.

### [LOW] The refill check is listed as a list-ending runner

**Location:** `_lym/plan/03-remove-rule.md:91`

**Issue:** Today `strayErr` is kept, the task-branch delete and the hand-off still run, and the error is returned last (`remove.go:298-305`, `:350-392`).
Card 3 contradicts itself: it names the refill check's `ErrStrayPathKept` among the errors that end the list, and it also says the check runs after the rule ends.

### [LOW] The delete runner's records-root branch has no input that reaches it

**Location:** `_lym/plan/02-teardown-child-rule.md:104`

**Issue:** The reader resolves the records store before any delete runs.
So the runner's failed lookup needs `RecordsRepoRoot` to succeed and then fail within one process, and no named test drives it.

### [LOW] Card 8's partial-facts verdict has no shape among its targets

**Location:** `_lym/plan/08-remote-leftover-rule.md:29`

**Issue:** The probes read their ancestry answers only on the path that needs them (`remoteleftover.go:115-199`).
A false boolean cannot say "not read".
The card creates no type or field that names the next fact.

### [LOW] The moved-origin lease rows are credited to core rows

**Location:** `_lym/plan/02-teardown-child-rule.md:117`

**Issue:** The two rows of `TestRemove_LeasedWeftDelete` where origin moved assert a lease that git rejects (`removeremote_integration_test.go:82-102`, `:170-195`).
Those rows are interleaving tests of the kind D6 keeps on the git side.
Their real holders run the same `deleteWeftBranchOnRemote`: `pairbranch_archive_integration_test.go:112-138` and the child test's hook row (`remoteteardown_integration_test.go:95`).

## Focus verdicts

- **Owed pushes against a failed read (cards 2 and 5):** no caller can tell the failure from nothing owed (F1). The error text, the `ErrArchiveFailed` wrap and the entry field are also undecided (F2, F4).
- **Every other child read (card 2):** the planned path is undecided for non-transport failures (F2). The records-root branch is unreachable (F17).
- **Order and number of reads (card 2):** the ancestry reads come earlier and more often than today (F6). The tag, tip and task reads keep today's order. The owed tags' local read moves in process, which is fewer processes than today.
- **Driving each rule on the core's types (cards 2–5):** results have no channel (F4). `OwedTagPushes`' composition needs F1. `RefuseRemoval`'s two returns fit.
- **Mid-flow rereads (card 3):** the tag sits on the pre-commit tip (F3). A failed delete stops the list (F8). The refill check is listed as a list-ending runner (F16).
- **Claims about today's code (cards 3–6):** F8, F9, F12, F13 and F16. Prune's three passes and their texts match `prune.go`.
- **The core leaf (cards 1 and 5–9):** wording needs engine-only names (F7). The repo-invariants lens found that the core is in the vocabulary scans' owner set and that no owner map names a moved symbol.
- **Deleted and thinned tests (all cards):** F11 and F19. The `TestRemove_PendingRecordsAreCommittedAndArchivedOnce` gap is covered by F3's fix. The prune and cleanup deletions that were checked have holders.
- **Acceptance criteria and D6 (cards 2–7 and 9):** each moved flow has a seam test. Card 3's dirtied-target row and the hook row are reachable. Exact-mutation assertions are planned for remove, remote-warp, prune, the child and the settle. Card 9 asserts an empty record.
- **Card 7's move to `internal/pairteardown`:** not a defect. `RunPush{Parent}` reaches `HandOverTips` (`internal/pairteardown/handover.go:258-265`), and the fixture plants the takeover.
- **New targets against each other (cards 2, 8 and 9):** F5, F9 and F18.
