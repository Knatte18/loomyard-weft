```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the consistency lens over the F1 and F2 fix changes.

Sets left unchecked: none. F1's set (fixed polls and state waits in `lymnet/testkit` and `internal/farmlive`) and F2's set (`stayLinked`'s callers and the users of the round line) were both searched again. The code sites agree with the fix, and the change description does not.

1. **LOW: `_lym/landing/summary.md`, "Listener state waits" and the "Where the fallback stays" bullet.**
   The change description still describes the farmkit wait as it was before the F1 fix.
   - Line 13 says "If the directory can't be watched, the old 5 ms poll still runs."
   - Line 34 says "A wait whose directory can't be watched still polls with `time.Sleep`".
   - `awaitState` now watches the parent while the record's directory is missing, and polls only when neither can be watched. Its new doc comment says so.
   - Line 18 already uses the "neither directory" wording for `waitUntil`, so the two bullets now describe the same mechanism differently.

2. **LOW: `_lym/landing/summary.md`, "Peer service link rounds".**
   - Line 22 says "They now wait until the side that could push has weighed a push three more times."
   - `stayLinked` now waits for `from+4` round lines, so that three rounds are decided and sent.

Tool calls:
- grep for sleeps, polls and state reads in `lymnet/testkit` and `internal/farmlive`: my context did not hold a search of those trees after the change.
- grep for `stayLinked`, the round line and related wording across Go and Markdown, and in the change description: my context had no repository-wide search for them.
- Read `_lym/landing/summary.md`: my context did not hold the file.

No throwaway repository was created.
