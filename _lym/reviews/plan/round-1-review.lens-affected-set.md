```yaml
lens: affected-set
outcome: reported
```

Lens affected-set: for each change the cards make, I listed everything that reads or asserts it and which cards cover it.

**Per change: the set found, and the cards that cover it**
- **`ReadUpstreamTakeover` return type (card 4).** Readers are `takeoverStop`/`primeTakeovers` (cards 3 and 4), `loomcli` `runHandOver` (card 4), `adoptcli` `TestAdoptIntegration_SecondCloneTakesOver` (card 4), `TestTakeOverRun` helpers (card 4) and `rejectedtakeover` rows (moved in card 4). Fully covered.
- **`OriginParentRunStatus` / `OriginBattenStatus` returning bytes (card 4).** Readers are `adoptcli` `hubDepsAs` (card 4), `pairteardown` `HandOver` and `HandOverOwnedElsewhere` (card 4), and `TestOriginRunStatus` (card 4). No test asserts the parse-error text that changes (`adoptcli`, `pairteardown` and `loomcli` tests searched). Fully covered.
- **`TakeoverError.Entry` / `HandOverRequest.Entry` type (card 4).** Readers are `pairteardown` `PushRun` and `HandOver`, `TestHandOverTips`, `TestReturnToPreviousTransition`'s given-up row and `requireHandOverMark` (all card 4). The `pairteardown` handover fixture only plants shed's record and compares `.Machine`, which matches card 4's claim. Fully covered.
- **`StatusCodec.Takeover` and `RunLocks.StatusLock` fields (card 2).** Only `internal/fabriccli/requiredseams.go` builds these struct literals (card 2). The `cmd/lym/uncontainedwrite_test.go` reason text stays true. Covered.
- **The new push codec refusal (card 4).** The only test that unsets the codec is `TestInstallRequiredSeams`, which card 4 covers.
- **`TestRejectedRecordsPush_ReadsTheTakeover` moving to `internal/shedengine` (card 4).** Readers are `pattern/PATTERN-run-fsm.md:65`, and research and benchmark docs, which are measurement reports and exempt. **Partly covered: the PATTERN background is missed.**
- **`mergeState` → `fabriccore.MergeRecord` (card 9).** Readers are `export_test.go` conversions (card 9), the `destroy.go:2796` `resetMergeSides` comment (card 9) and the `mergecrucible_integration_test.go:497` comment above a test card 10 deletes. Covered.
- **Merge reason constants moving to the core (card 9).** Readers are `mergeerrors_test.go` and `mergevocab_test.go` (card 9). `fabricvocab` already holds `internal/fabriccore` in its owner set (`internal/fabricvocab/fabricvocab.go:19`). Covered.
- **`deleteMergeState` staying in `mergestate.go` (cards 9 and 10).** The `cmd/lym/destructiveguard_test.go:103` allowlist entry stays true. Held.
- **Deleting `skippedPath`, `integrateConflict`, `handOverNotice` and `originStatusAtTip` (cards 4, 6, 7, 8).** Each has users only in the file its own card edits. The hand-over notice text that `pairteardown/handover_integration_test.go:239` asserts is unchanged. Covered.
- **Deleting `recheckMergePreconditionsUnderLock` and `selfAbortMergeAttempt` (card 10).** Comment readers are at `mergelock_integration_test.go:308-311`. **Not covered.**
- **Deleting `concludeMergeSides` and `recordedMergeGoneReason` (card 11).** Comment and doc readers are `mergein_recovery_integration_test.go:99,256,453` (covered by card 11), `mergecrucible_integration_test.go:360` (missed) and `internal/fabricengine/doc.go:521` (missed: card 11 lists `doc.go` only under Extends). **Partly covered.**
- **`Snapshot.Merge` and the new `Action` fields (cards 10 and 11).** No reflective test runs over `Snapshot` or `Action`. `fabrickit`'s `TestBuilder` checks only its own setters. Held.

**Findings**

1. **MEDIUM**, consistency, `_lym/plan/04-takeover-shed-cut.md`.
   - Summary: card 4 moves `TestRejectedRecordsPush_ReadsTheTakeover` into `internal/shedengine`, but `pattern/PATTERN-run-fsm.md` still says the rule is held by that test "in `internal/fabricengine`". No card edits that background, although D7 says every PATTERN background naming a moved symbol moves with it.
   - Evidence: `pattern/PATTERN-run-fsm.md:65`; `decision-record.md` D7, line 133.
   - Fix: card 4 lists `pattern/PATTERN-run-fsm.md` under Edit and changes the line to name the test in `internal/shedengine`.

2. **LOW**, consistency, `_lym/plan/11-merge-lifecycle-rule.md`.
   - Summary: card 11 deletes `recordedMergeGoneReason` and `concludeMergeSides` but misses two readers. `internal/fabricengine/doc.go:521` names `recordedMergeGoneReason`, and card 11 holds `doc.go` only under Extends, which adds text and rewrites none. The comment at `mergecrucible_integration_test.go:360`, above the kept `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded`, names `concludeMergeSides`, and it is not in card 11's list of comments to rewrite.
   - Evidence: `internal/fabricengine/doc.go:521`; `internal/fabricengine/mergecrucible_integration_test.go:360`.
   - Fix: move `internal/fabricengine/doc.go` to card 11's Edit and rewrite that sentence. Add `internal/fabricengine_test#TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded` to Edit with its comment renamed.

3. **LOW**, consistency, `_lym/plan/10-merge-in-rule.md`.
   - Summary: card 10 deletes `recheckMergePreconditionsUnderLock` and `selfAbortMergeAttempt`, but the comment above the kept `TestMergeIn_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt` names both. Card 10 lists that test only under Uses, so the comment goes stale.
   - Evidence: `internal/fabricengine/mergelock_integration_test.go:308-311`.
   - Fix: move that test from Uses to card 10's Edit and rename the comment to the core rule's under-lock recheck and the failed-start reset actions.

One thing outside this lens: card 4 says no shed data is left in `takeoverrun_integration_test.go`, yet the conflict row it keeps "as it is" still commits `statusJSON(...)` (lines 218 and 226). That is for the handler.

Tool calls:
1. `pairteardown` tests' uses of `HandOver` and `.Entry`, `fabriccore`/`fabrickit` reflective tests, and the `fabricvocab` owner set: none were in the manifest.
2. Line 1–66 of `fabrickit/builder_test.go`, and file-name allowlist keys for the moved merge, takeover and hand-over files: to check field-coverage tests and scan owner maps.
3. Mentions of moved symbols in the `doc.go` of each affected package, and parse-text assertions in the callers' tests: the manifest held only the `fabricengine` `doc.go` Required-seams section.
