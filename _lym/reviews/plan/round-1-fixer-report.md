---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The validator-rejected target row keeps its wording instead of dropping it as proposed: the engine words that refusal's way forward itself (internal/fabricengine/anchortarget.go:36, `%w; choose another directory of the warp checkout`), no core row words it, and anchorchange_integration_test.go:318-320 is the one test of that text. The reserved-segment and killed-record rows drop their wording as proposed, since AnchorSegmentRefusal and AnchorChangeRefusal word them."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Round 1 fixer-report — plan

## Changes

- **F1** (card 8): `TestOneRepositorySecondMachine_AdoptPullAndReplay` and `unwireJunctionsHostileCase` were added to **Edit:**.
  The Intent now judges every test of `onerepository_lifecycle_integration_test.go` and `droplocal_integration_test.go`:
  - The `OwnerArchivesAreTaggedInTheNamespaceAndReadBackBySecondMachine` subtest goes. `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart` holds what it asserts (ownerarchive_integration_test.go:163).
  - Every other test and subtest stays and names the rule it alone guards. `PlainArchiveTagsOnOrigin` has no other test. `DropLocal` has no other behaviour test; cmd/lym/destructiveguard_test.go lists only its signature.
  - The two tests other cards touch are judged too.
  - ImpactSummary, Commit line and the overview's card index entry are updated.
- **F2** (card 1): `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted` moved from **Delete:** to **Edit:**. It now matches `*fabriccore.ErrInvalidSnapshotTag`.
  `AnInvalidTrailerCommitsNothing` and `InvalidTrailerKeyIsRefused` stay, as the rows that reach `ValidateTrailer` through the two verbs.
  - Checked: `CommitWithTrailers` validates before `f.commit` (commit.go:90-94).
  - Unverified: that each kept row fails once the verb's validation call is removed. No code changed this round, so nothing ran.
- **F3** (card 4): on a lock-directory or weft-write-lock failure, `Apply` now runs `AnchorRollback`'s list through `runRule` with no lock, as moveWeft does today (anchorchange.go:436-444).
  - The lock function marks its own failure, so `Apply` tells that error from every other.
  - A real hub cannot make that lock fail, because the lock directory also holds the move lock `BeginAnchorChange` takes (moverecord.go:22). So `anchorSeams` (moved from **Uses:** to **Edit:**) gains `weftLockFail`, set by a new `SetAnchorWeftLockFailForTest`.
  - `TestAnchorChange` gains a failed-weft-lock row.
- **F4** (card 4), fixed differently: every refusal row is named as kept or dropped.
  - The reserved-segment and killed-record rows, and the held-lock row with no record, assert the refusal and an unchanged weft, not the wording.
  - The validator-rejected row keeps its wording. The proposal's "not its wording" was not made for it; the reason is in the frontmatter.
  - The link, tracked-directory, real-wired-name, no-marker and porcelain rows stay unchanged. Only the empty-marker row drops.
  - The restore-failure row keeps its both-`.lym` refusal. There is no separate both-`.lym` row.
- **F5** (card 3): `LocalWeftAheadWithAReAnchorNotYetPushed` stays, as the one row that pins `reset=true`.
  `TestDropLocal` no longer changes, so it left card 3's **Edit:** list and its ImpactSummary.
- **F6** (card 5): the `OriginRemoved` and `OnlyABranchMergeSettingLeft` rows stay and now assert `errors.Is(err, ErrRecordsLayout)` (recordslayout.go:28-30, 91).
  Unverified: that the rows still fail once the code they cover is broken, now that they assert the sentinel instead of the wording.
- **F7** (card 6): `TrailerCommits` left **Edit:**, and `FirstParentPositions` now names `AnchoredFileFirstParentHistory` as its one engine caller.
- **F8** (card 10): `cmd/lym#testOnlyCodeAllowed` was added to **Edit:**. The Intent states that no chain entry stands and that the doc comment drops "a fabric-core chain part or".
  Checked: `pattern/PATTERN-test-only-code.md` holds no allowance text, so it is not changed. ImpactSummary and the overview entry are updated.
- **F9** (card 11): the command is now `lym gate test --wait --tier 1 --all`. The before side runs through `env -C <checkout>` and the after side in this branch's tree. Totals come from the tier summary line, and package times from the gate's report.
  - Checked: `--help` says `--all` "run every tier over its all_targets".
  - Unverified: that a run in a detached checkout of d87a9ce24 uses that checkout's own gate.yaml and reports per-package times.
- **F10** (card 2): the card now states what a failed warp commit returns (commit.go:239-243). It gains a `CommitVerdict` row and names `TestCommit_PartialFailure_WarpCommitFails`.
- **F11** (card 4): `AnchorChangeRefusal` drops the no-upstream case.
  - A new `FieldAnchorUpstream` is read under `PhaseUnderLock` after `ActionAnchorUnwire`, and its error is kept in the facts. A failed read, or no fetched upstream, lists `AnchorRollback` (anchorchange.go:463-471).
  - The `TestAnchorChangeFlow` rows were changed to match.
- **F12** (card 5): **Delete:** now names the file `recordslayout_refnames_integration_test.go`.
- **F13** (card 7): the bullet names `onerepository_lifecycle_integration_test.go` as the test's home, and both files' `boardkit` imports go.
- **F14** (card 2): `recordsgit.go`'s header drops the Warp-SHA trailer and correspondence claim, and the unborn-warp line with it.
- **F15** (card 1): `trailer.go`'s header is reworded to `TaskCommitOf`.
- **F16** (card 8): `unwireJunctionsHostileCase`'s doc comment speaks of the one anchor.
- **F17** (card 2): `commitweftpaths_test.go`'s header drops `weftCommitPathspec`.

`lym loom validate-plan` answers `ok: true`, with informational findings only.
No test changed this round, since the round edits plan cards only, so nothing was red-checked.

## Self-check

- fix-claims, LOW, card 8 "the one test of its verb" overclaims, since refusal tests exist: fixed. The text now says "successful path … where other tests reach only refusals".
- fix-affected-set, LOW, no separate both-`.lym` row exists: fixed. The restore-failure row keeps that refusal without its wording.
- fix-consistency, MEDIUM, card 8's cross-reference to cards 5 and 7 was false and left the reconcile and cleanup test unjudged: fixed. Both tests are now judged in card 8.
- fix-consistency, MEDIUM, the no-record held-lock row was listed "unchanged" against the held-lock sentence: fixed. It now asserts the refusal, not the wording.
- fix-consistency, LOW, `AnchorChangeRefusal` still named `integrate`: fixed.
- fix-consistency, LOW, the `AnchorRollback` lock sentence was stale for the lock-failure path: fixed.
- fix-consistency, LOW, card 4's ImpactSummary was stale: fixed.
- fix-consistency, LOW, the overview's card index entries 8 and 10 were stale: fixed.
- fix-proposal, MEDIUM, the validator row must keep its wording (anchortarget.go:36): fixed. F4 is now fixed-differently.

## Disputed

None.

## Deferred

None.

## Rulings

None.
