```yaml
lens: fix-affected-set
outcome: reported
```

Checked the sets behind both findings. I left none unchecked.

- **F26 (local steps between the sibling removal and `hold.finish`):** in `remove.go:291-327` these are `removeAfterTeardownHook`, the refill check and `strayErr`, `deleteWarpBranch`, the two `ClearPushFailure` calls, `dropHeldRecordsRef`, `housekeepHook` and `housekeepStores`. Card 3's new text places every one of them, and no other card in `_lym/plan` still says "after the rule ends" or mentions the clears, the ref drop or the housekeeping.
- **F27 (the no-origin rule hiding the task-branch delete):** no card in `_lym/plan` still says "with no origin remote, nothing". Card 2's line 103 talks about owed pushes only, for each store separately, so it is unaffected. Both new rows are in `TestTeardownChild`.

Outside my lens: `RemoteSkippedReason` ("no remote deletion attempted") in today's `remove.go:347-349` is untouched by the fix. It stays even though the task-branch delete still runs on origin.

no findings

Tool calls:
- grep of `_lym/plan/*.md` for the old "after the rule ends" and no-origin wording and for the clear, ref-drop and housekeeping names. My context held only cards 2 and 3, not the other plan cards.
