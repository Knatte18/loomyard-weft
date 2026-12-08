```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the set-shaped findings' searches over the fix.

Findings left unchecked: none of the set-shaped ones (F1, F5, F8, F9, F10). F6 and F7 are single sites, so I ran no search for them.

- **LOW**, `internal/fabricengine/housekeeping.go:3-5` (file header, F5).
  - The header still says "Once a day per store it deletes the local archive tags … It then repacks", then adds "The pruning full gc also runs once a day".
  - Since F5, `compactStore`, tag expiry included, can run twice in one day: a geometric repack under a live pair, then the pruning run on the first idle removal. So "once a day per store" for tag expiry no longer holds.

Otherwise the sets are covered:
- **F10:** every `remoteTagsUnder` caller passes the new argument, and only housekeeping passes a deadline.
- **F1:** I found no other site outside `_lym` and `docs/research` that still says local archive tags are never deleted.
- **F8 and F9:** I found no other description of the old `gc --auto`-only behaviour or of the one-sided retention bound.

No throwaway repositories created.

Tool calls:
1. Grep for "archive tags stay / never deleted" wording, because my context held only partial greps of those statements.
2. Grep for compaction, gc and retention-bound wording plus `remoteTagsUnder(` callers, to rerun the F5, F8, F9 and F10 sets after the edits.
