---
dispositions:
  - id: F1
    disposition: ruling
    reason: "Parent's added entry 'TakeOverRun, HandOverTips and DiscardTaskBranch carry D3 as core rules' chose option (a); cards 5, 6 and 8 now run the three verbs as core rules through runRule, each with a tier0 flow table and its kept tier1 test as the flow's seam test."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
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
    disposition: ruling
    reason: "Parent's added entry 'Origin record readers return the tree path so the printed parse error stays' chose option (b); card 4's two readers return the record's place beside the bytes and found, carrying the tip and root with the tree path so callers can print today's text."
---

# Plan fix, round 1

## Changes

- **F2** — card 4: `pattern/PATTERN-run-fsm.md` added under **Edit:** after `internal/fabricengine/doc.go`.
  An Intent sentence says the held-by line names `TestRejectedRecordsPush_ReadsTheTakeover` in `internal/shedengine`, beside `TestHandOverTips` and `TestPushRun_HandsOverOnATakeover`.
- **F3** — card 11: `internal/fabricengine/doc.go` moved from **Extends:** to **Edit:**.
  Its sentence naming `recordedMergeGoneReason` now names `fabriccore.JudgeRecordedMergeGone`.
- **F4** — card 4: the conflict row commits `{"kept":"local"}` and `{"kept":"old"}` at the fixture's status path, in place of `statusJSON("Local")` and `statusJSON("Old")`.
- **F5** — card 4: `AParentRecordsCommitOriginLacksIsArchivedAndKeptAcrossTheRetry` is kept.
  The card names the rule it alone guards: the root owner tag, and the replay across the parent branch's retried push.
- **F6** — card 10: dropped the unmappable arm of `MergeIn`'s conflict and the sentence keeping it.
  The conflict bullet now ends `MergeIn` with the unified list, and the `TestMergeFlows` row asserts only that.
  The verdict's "unmergeable" stop and its `*ErrUnmergeableState` mapping went with the arm, since that arm was their only source in this card.
- **F7** — card 3: dropped `JudgeTakeover`'s zero-names and empty-slug arm, its two `TestJudgeTakeover` rows, and the sentence saying they pin `takeoverStop`'s guard.
- **F8** — card 4: replaced the refusal-set sentence with the one F8 proposed.
- **F9** — card 10: `TestMergeIn_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt` moved from **Uses:** to **Edit:**.
  Its comment now names the core rule's under-lock dirt recheck and the failed start's reset action.
- **F10** — card 11: `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded` added to **Edit:** and to the list of renamed comments.
  Card 9 drops it from **Uses:**.
- **F11** — card 2: `internal/shedengine/doc.go` added under **Edit:**.
  Its status codec section now names `ParseStatusTolerant`'s `Takeover` field as the source of the takeover decoder.
- **F12** — card 2 puts the tier0 test in `internal/shedengine/takeoverentry_test.go`.
  Card 1 names its tier1 file, `internal/shedengine/takeoverrun_integration_test.go`.
  Card 4's moved-tests heading names that same file.
- **F13** — card 11: a `TestMergeLifecycleFlows` row for `MergeAbort` over a record whose records outcome is empty, listing the reset and the record delete.
  The row is named beside the attempt-incomplete row as what holds the deleted test.
- **Overview**: the intro, the card index lines of cards 5, 6 and 8, and the action-kind and stepped-read decisions now match the F1 ruling.
  The shared decision "which flows run through `runRule`" was rewritten to match too.
  The status-reader sentence now cites the F14 entry.

The plan validator (`lym loom validate-plan`) answers `ok: true` after the last edit.

## Self-check

- fix-consistency, MEDIUM: card 4's "unwrapped by anything else" parse-text claim.
  fixed. The callers keep their outer "read its batten record on origin" wrap around `parse <at>: …`.
  The same finding came from fix-claims, finding 1.
- fix-consistency, LOW: card 5 names an outer verdict it never creates — fixed: the engine wraps a failed archive from the list's last outcome, and every other failed action returns its runner's own error.
- fix-consistency, LOW: card 5 never says `Snapshot` gains `Land` — fixed.
- fix-consistency, LOW: card 4's ImpactSummary omits the readers' new `at` return — fixed.
- fix-claims, MEDIUM: card 6 dropped today's no-upstream exit after the post-push reread — fixed: the arm is stated, and a `TestHandOverFlows` row covers it.
- fix-claims, LOW: card 3's `TakeoverSlugs` text does not say an empty named run adds nothing, now that `JudgeTakeover`'s empty-slug arm is gone.
  fixed. The text says it, and a `TestTakeoverSlugs` row covers it.
- fix-affected-set, LOW: `syncedToUpstreamReason`'s doc names `syncSideBeforeMerge`, which card 10 deletes.
  fixed. Card 10 lists it under **Edit:** and renames the sentence.
- fix-affected-set, LOW: `fabriccore.MergeRecord`'s field comments, carried over by card 9, name `mergeAttemptIncompleteReason` and `concludeMergeSides`, which card 11 deletes.
  fixed. Card 11 lists `MergeRecord` under **Edit:** and renames them.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

- **F1**: the ruling asks cards 5, 6 and 8 to run `TakeOverRun`, `HandOverTips` and `DiscardTaskBranch` as core rules through `runRule`, each with a tier0 flow table and its kept tier1 test as the seam test asserting the snapshot.
  Carried out:
  - Card 5 adds `TakeOverRule`, plus `TakeoverLandRule` for one branch's landing.
    The land runs as an `ActionTakeoverLand`, whose runner drives the rule through its own `runRule` under that branch's push lock, so the lock is held where it is today.
    The card adds `TestTakeOverFlows`, and `TestTakeOverRun` asserts the snapshot through `TakeOverSnapshotForTest`.
  - Card 6 adds `HandOverRule` and `HandOverVerdict` and `TestHandOverFlows`, with `TestHandOverTips` asserting the snapshot through `HandOverSnapshotForTest`.
    It deletes one more row, held by the flow table.
  - Card 8 adds `DiscardRule` for the local half and `DiscardOriginRule` for the remote half, which the teardown child's `SeamDiscardOrigin` call runs.
    It also adds `DiscardJob`, `DiscardVerdict` and `TestDiscardFlows`, with `TestDiscardTaskBranch`'s kept row as the seam test through `DiscardSnapshotForTest`.
    The plain-fact `JudgeDiscardTips` is folded into the rule.
  - The overview's shared decision now names these three flows, keeping only the weft integration, which is no verb, on the engine's step order.
  - One stated bound: the owner archive of one side stays a single `ActionOwnerArchive` running `archiveOwnerTip`, since `ArchiveOwnerTips`, a verb outside this part, shares it (D9).
  Parent not told; nothing in the ruling was mistaken or redundant.
- **F14**: the ruling asks `OriginBattenStatus` and `OriginParentRunStatus` to return the record's tree path beside the bytes and found, with callers wrapping `parse <path> at <tip> in <root>` as today.
  Carried out in card 4, with one extension.
  A bare tree path leaves the callers without the tip and the records root that message prints: `internal/fabricengine/handover.go:226-236` builds it from all three, and `internal/adoptcli/deps.go:69-70` holds neither.
  So the readers return `at`, `<path> at <tip> in <root>`, and the callers wrap `parse <at>: <error>` inside their own outer wraps.
  The parent was told once, without `--expect-reply` (creel #3691).
