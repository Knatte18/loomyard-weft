```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

1. **LOW**: new `weaverengine.ParseState` (`internal/weaverengine/state.go`) leaves its twin in the same package unchanged.
   - `restorableVersion` (`internal/weaverengine/active.go`) still decodes a committed copy with its own `var parsed State; json.Unmarshal(version.Data, &parsed)`.
   - That is a second decoder of the same bytes into the same type, beside the new named one. It is the same kind of duplicate F4 removed from that file for the state path.
   - The new `state.go` header says "ParseState decodes a committed copy".

2. **LOW**: the new `## Design decisions` bullet in `_lym/landing/summary.md` says "Weaver does not commit it until the resumed attempt ends, so the attempt's recorded start closes the wait", with no limit on when that holds.
   - `readBatchWaits` can read that start only from a later commit.
   - In a run in flight whose resumed Weaver attempt is still running, the file has no next commit, so `pending` stays open. `runWaits` runs it to the snapshot, and the running attempt counts under `batch_waiting` until it commits.
   - The bullet should say the start closes the wait once the attempt has committed.

I found nothing else out of step. The F4 replacement, the F5 comment, the `reportengine/doc.go` wait paragraph, the tip-holds-neither bullet, the test row name and comments, and the phase tables agree with the changed code.

Tool calls (1 of 6):
- `git diff` of `timingspans.go`, `runs.go` and `websterengine`, plus a `git grep` for committed-copy decoders and wait wording. My context lacked those diffs and any search of the docs.

I created no throwaway repositories.
