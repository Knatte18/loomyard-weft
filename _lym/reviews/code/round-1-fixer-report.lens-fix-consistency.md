```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for agreement with its surroundings.

**LOW**: `_lym/landing/summary.md`, `## Changes`, the bullet "The tests pass a no-op backoff sleep."

The F2/F3 change made this sentence stale, and the fix edited only the `## Merge danger` section of the same file.

Evidence:
- `TestSetOwners`' refusal rows now pass `recordDelay` and assert the delays against `wantBackoff`.
- `TestBoard_SetStatusPushed`'s table rows now pass a recording closure and assert the delays.
- `TestHandOverOwnedElsewhere/AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark` now passes a counting sleep and asserts `sleeps != 0`.

The sleeps still return at once, but several are no longer no-ops: they record, and rows assert on what they record. Wording such as "backoff sleeps that return at once, recorded where a row asserts them" would agree with the tests.

Nothing else disagrees:
- The new `HandOverOwnedElsewhere` doc agrees with the `RunPush` field docs and with the code.
- The new Blast radius line agrees with the diff's file list.
- The `*.md` search outside `_lym` found no twin of the corrected doc claim. Its only hits are in a dated measurement report, which records a past run.

Tool calls:
- One `grep` of `*.md` files for `HandOverOwnedElsewhere`, `RunPush.Notifier` and `BackoffSleep`: my context had not searched the docs for a twin of the changed claim.
