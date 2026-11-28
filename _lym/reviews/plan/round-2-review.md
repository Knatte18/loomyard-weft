---
verdict: BLOCKING
findings:
  - id: F20
    severity: BLOCKING
    class: design
    location: _lym/plan/02-teardown-child-rule.md:127
    summary: "pushOwedTagsByRule settles only a transport ReadFailure and a failed push; an auth-refused or other non-transport tag read comes back from runRule as a fieldReadError (`read <field> of the <store> store: ...`) that the card neither unwraps nor wraps in ErrArchiveFailed for SettleGonePairTeardown and deleteLeftoverUnderLock, and the reader's `today's text` plus the helper's own listing prefix around <detail> can print that prefix twice."
    fix: "In card 2: state that the reader wraps a FieldArchiveTags failure once, without the sentinel, as `push the archive tags of <slug> that only <dir> holds: list the archive tags on origin: <err>` in today's quoting, and that ReadFailure.Detail carries that whole text. pushOwedTagsByRule returns that Detail wrapped in ErrArchiveFailed for a ReadFailure, and for an error runRule returns it unwraps the fieldReadError and wraps its inner error in ErrArchiveFailed, adding no second prefix; TeardownResult adds none either. Hold the non-transport path in the engine row of F24 with a second case that points the code origin at an existing directory holding no repository and asserts the listing text once, the ErrArchiveFailed text and no `read archive_tags` prefix."
  - id: F21
    severity: BLOCKING
    class: design
    location: _lym/plan/02-teardown-child-rule.md:96
    summary: "`Any other read failure ends the run` with the archive error covers the code side's task-tip read, so an auth-refused ls-remote or a fetch of a branch deleted since the lookup (neither a transport failure) reports a failed records archive and returns ErrArchiveFailed, where today deleteTaskBranchOnOrigin (remove.go:594-603) turns every such error into the task delete's kept reason with failed set."
    fix: "In card 2's Facts and Rules: state that the reader never returns an error to runRule for the code side's task-tip lookup or fetch. It records any failure, transport or not, in the code TeardownSide with today's text (remoteHeadTip's own error, or `fetch task branch <branch> from origin: <err>`); the rule then lists no task delete, and TeardownResult copies the text as the task delete's kept reason with failed set, leaving the archive error empty. Replace the sentence on a ReadFailure of the task tip with this, add a TestTeardownResult row for it, and add a seam-test row that points the code origin at an existing directory holding no repository on a job with delete_task_on_origin, asserting that the failed step is the task delete and not the records archive."
  - id: F22
    severity: BLOCKING
    class: design
    location: _lym/plan/05-cleanup-remote-warp-rule.md:50
    summary: "Card 5 has the owed pushes both composed inside the RemoteWarpDelete rule (Snapshot.Teardown filled, a ReadFailure listing no delete, TestRemoteWarpSweep rows) and run through card 2's pushOwedTagsByRule, an engine function with its own runRule that returns only an error, which no core rule can compose or see a ReadFailure from."
    fix: "In card 5: add `plan:internal/fabriccore#SeamOwedTagPushes` -> `const SeamOwedTagPushes = \"owed_tag_pushes\"` under Create. Replace the text from `then OwedTagPushes over the code store alone` through `as today's pushLocalArchiveTags(...)` with: then an ActionSeamCall of SeamOwedTagPushes, whose runner calls pushOwedTagsByRule with a discard-kind job of the slug and no task tip, so the code store's tags are read with none left out; a failed call fills Error with the outcome's Detail, which is the helper's whole error text, and lists no landed reread and no delete. Drop the Snapshot.Teardown fill, and in TestRemoteWarpSweep replace the failed-owed-push and ReadFailure rows with one failed seam-call row. The overlay check over this fix, with F23's and F24's, reported no new finding."
  - id: F23
    severity: BLOCKING
    class: design
    location: _lym/plan/03-remove-rule.md:96
    summary: "The removal's lists reread only FieldLocalRefs after the commit and FieldTaskBranchDelete after the branch delete, so no reread carries what remains after the two worktree removals, although the sibling-failure branch needs `the reread pair`, DeleteWeftOnOrigin needs `no local records branch`, and the worktree and sibling steps need the paths' presence (remove.go:274, 452, 458-463, 363)."
    fix: "In card 3: add `plan:internal/fabriccore#FieldRemovedPair` -> `const FieldRemovedPair Field = \"removed_pair\"` under Create. State that the list holding the two worktree removals and the task-branch delete rereads FieldRemovedPair and FieldTaskBranchDelete, also when it ends on the failed sibling removal. FieldRemovedPair reads only what removeSibling and removePair read after teardown today (whether the task worktree path and the sibling worktree path are present, and weftBranchExists for the sibling branch), never inspectPair or the merge probes, and RemoveFacts holds them apart from the pre-removal PairFacts. Name those facts in the sentences on the failed sibling removal, RemovalJob's DeleteWeftOnOrigin and RemovalResult's steps, and add TestRemoval rows for a failed sibling removal with the sibling gone (the list goes on to the branch delete) and still on disk (it ends)."
  - id: F24
    severity: BLOCKING
    class: consistency
    location: _lym/plan/02-teardown-child-rule.md:148
    summary: "PATTERN-test-speed: card 2 tests the unexported pushOwedTagsByRule through a new PushOwedTagsByRuleForTest export, although the surface that uses it reaches the same failure: CleanupRemoteWarpWithHookForTest can break the code origin after enumeration, before deleteLeftoverUnderLock reads origin's tags."
    fix: "In card 2: remove the `plan:internal/fabricengine#PushOwedTagsByRuleForTest` and `plan:internal/fabricengine_test#TestPushOwedTagsByRule_UnreadOriginTagsFailWithTheListingText` Create lines, add `internal/fabricengine_test#TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate` under Edit and `internal/fabricengine#CleanupRemoteWarpWithHookForTest` under Uses. Replace the helper-test sentences with a tier1 row of that test: over sweepFixture, tag gone-landed's origin tip locally with its archive tag name, call CleanupRemoteWarpWithHookForTest with a hook that runs mustBreakOrigin on the code repository, and assert entry.Error holds the listing text behind ErrArchiveFailed's message, the branch still on the bare origin and no tag pushed. State that this row holds the ReadFailure check the gone-pair settle shares. The overlay check over this fix, with F22's and F23's, reported no new finding."
  - id: F25
    carries: F19
    severity: LOW
    class: consistency
    location: _lym/plan/02-teardown-child-rule.md:144
    summary: "Card 2 names the seam test's removeBeforeWeftDeleteHook row as a holder of the moved-origin lease rows, but that hook only records the event and checks the tag and the lock (remoteteardown_integration_test.go:95-103); it never moves origin, so no lease is rejected there."
    fix: "In card 2's Tests paragraph, delete `and by the seam test's removeBeforeWeftDeleteHook row, which the seam test keeps, both running the same deleteWeftBranchOnRemote` and name TestCleanup_ApplyArchivesEachOrphanBeforeDeleting's OriginMovedBeforeTheDeleteKeepsItsBranch row alone as the holder, saying it runs the same deleteWeftBranchOnRemote."
prior:
  - id: F1
    status: resolved
    answer: "A transport ReadFailure now reaches both callers through pushOwedTagsByRule; the fixer's different shape is accepted for F1's defect. Its non-transport gap, its place in card 5 and its test are F20, F22 and F24."
  - id: F2
    status: resolved
    answer: "The two seam rows are accepted: gitexec/transport.go reads a missing path as transport and an existing non-repository as a refusal."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "PairFacts.Remains states the remains rule once and keeps the three callers' signatures and errors."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: open
---

## Findings

### [BLOCKING] A non-transport tag read has no mapping at the owed-push helper

**Location:** `_lym/plan/02-teardown-child-rule.md:127`

**Issue:** `runRule` records only transport failures as `ReadFailure` and returns every other read error as it is (`internal/fabricengine/executor.go:125-131`, `:156-158`), with the text `read <field> of the <store> store: <err>` (`:31-34`).
Card 2 unwraps that error for `runRemoteTeardown` alone.
`pushOwedTagsByRule` is told what to do with a `ReadFailure` and with a failed push.
Today every failure of `pushLocalArchiveTags` wraps `ErrArchiveFailed` under one text (`archive.go:277-302`).
`SettleGonePairTeardown` returns that error and `deleteLeftoverUnderLock` prints it on the entry.
Line 95 also says the reader wraps each read in today's text, while line 128 puts the listing prefix around `<detail>`, so the plan does not say which layer adds it.

### [BLOCKING] A failed task-tip read becomes a failed records archive

**Location:** `_lym/plan/02-teardown-child-rule.md:96`

**Issue:** Today a failed `remoteHeadTip` or fetch of the task branch is returned as `(false, <text>, true)` and never sets the outcome's error (`remove.go:589-605`).
The notice then names the delete of the task branch on origin.
Card 2 keeps that for a `ReadFailure`, which is a transport failure only.
It sends every other read failure to the archive error wrapped in `ErrArchiveFailed`.
An authentication failure and a missing ref are not transport failures (`gitexec/transport.go`, `IsTransportFailure`).
So an in-process `Remove` would return an archive error after the archive and the records delete succeeded, and `RemoteCodeBranchKeptReason` would be empty.

### [BLOCKING] Card 5 names two incompatible owners of the owed pushes

**Location:** `_lym/plan/05-cleanup-remote-warp-rule.md:50`

**Issue:** The sentence has the rule list "no landed reread and no delete" on a `ReadFailure` of origin's tags, and the engine fill `Snapshot.Teardown` so `OwedTagPushes` reads it.
`TestRemoteWarpSweep` is to hold both endings as core rows.
The same sentence runs the pushes "through card 2's `pushOwedTagsByRule`", which card 2 creates as `func(...) error` with its own `runRule` and snapshot.
Built the first way, card 2's statement that `deleteLeftoverUnderLock` calls the helper turns false.
Built the second way, the core rows cannot be written.

### [BLOCKING] Nothing rereads the pair after the removals

**Location:** `_lym/plan/03-remove-rule.md:96`

**Issue:** Today `Remove` reads, after the teardown, whether the sibling worktree is still on disk after a failed removal, whether each worktree path and the sibling branch are gone, and `weftBranchExists` for `DeleteWeftOnOrigin` (`remove.go:274`, `:452`, `:458-463`, `:363`).
Card 3's text refers to "the reread pair" and "the rereads named above".
The only rereads it names are the post-commit `FieldLocalRefs`, read before any removal, and `FieldTaskBranchDelete`, which copies a kept result.
A list that ends on the failed sibling removal rereads only what its answer names (`executor.go:140-158`).
Rereading `FieldPair` instead would run the pair inspection and merge probes again, which D2 bars.
On stale pre-removal facts, `--remote` would never set `DeleteWeftOnOrigin` for a pair that had a records branch.

### [BLOCKING] The owed-push helper is tested past the surface that uses it

**Location:** `_lym/plan/02-teardown-child-rule.md:148`

**Issue:** `PATTERN-test-speed`'s background says an unexported helper is tested through the surface that uses it.
Card 2 adds an export and a test function for the helper because the gone-pair settle cannot reach a failed tag listing.
The remote-warp sweep, the helper's other caller, can.
`afterEnumerate` runs after the sweep's origin reads and before the apply loop (`cleanupremotewarp.go:109-122`).
`deleteLeftoverUnderLock` reads nothing on origin before the tag listing (`:148-175`).
`TestCleanupRemoteWarp_FailedTagPushKeepsTheCandidate` already plants the local tag this needs.

### [LOW] One named holder of the moved-origin rows never moves origin

**Location:** `_lym/plan/02-teardown-child-rule.md:144`

**Issue:** The seam test's hook appends `delete` to the event list and asserts the tag target and the held lock (`remoteteardown_integration_test.go:95-103`).
Neither of its rows moves origin's branch.
The cleanup row does hold the rejected lease, so only the second holder claim is wrong.
It would carry into the change description, which names each deleted test's holder.
Round 1's F19 proposed this holder, and that part of it was mistaken.

## Focus verdicts

- **Read failures through runRule (cards 02, 05):** not settled. The helper's non-transport path (F20), the task-tip read (F21) and the sweep's composition (F22). The child's records-side reads are settled.
- **Result channels (cards 02 to 05):** the runner-kept refusal texts have a channel and a row in each card. The post-removal facts of card 3 have none (F23).
- **Boundaries between mutations and later reads:** the post-commit records tip and the ancestry after the branch push are settled. The post-removal reads of card 3 are not (F23).
- **Failure handling inside card 3's action list:** the task-branch delete, `strayErr` and the hand-off's error match `remove.go`. The sibling failure rests on a missing reread (F23).
- **Callers of reshaped or deleted symbols:** no defect found. The searches over `internal` and `cmd` found each caller on a card at or before the one that deletes or reshapes its callee.
- **The core leaf:** the remote name reaches the teardown, cleanup and sweep facts, and the engine keeps the lock-held reason.
- **Facts read on demand (cards 08, 09):** no defect found. Both facts types tell unread from false, and the rows can be built.
- **Holders of deleted and thinned tests:** the reserved-slug and task-side status probe holders are right. One moved-origin holder is wrong (F25).

## Outside this round's incremental scope

These sit on text the round 1 fixes did not change, so they are not findings of this round.

- `_lym/plan/03-remove-rule.md`: the refill check, the push-record clears, the held-ref drop and the housekeeping are said to run after the rule ends, which is after the hand-off. Today they run before it (`remove.go:298-326`, `:354`).
- `_lym/plan/02-teardown-child-rule.md`: the bullet "with no origin remote, nothing" can be read to drop the task-branch delete, which today runs when only the records store lacks an origin (`remoteteardown.go:130-145`).
- `_lym/plan/07-owner-archive-rule.md`: `TestArchiveOwnerTips` keeps one diverged row, and no holder is named for its `AnUnreachableOriginFailsTheArchive` row.
