```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (F1, F3/F4, F6, F7, F8) for cases where the proposal itself is wrong or breaks something.

1. **LOW**, F7, new sentence in the `Bolt.PushRecorded` doc (`internal/fabricengine/bolt.go`): "The replay's fetch runs before that lock is tried, so a failed fetch is a failed push even while the lock is held."
   - This overstates. A failed fetch is an unnamed retry error, which `pushClassified` retries over the push backoff; its doc says "Retries continue while each fails with a bare rejection or an unnamed error such as a failed fetch".
   - Concrete case: the board write lock is held, the first fetch fails and the next succeeds. The retry then reaches the try-lock and defers, so no failed push is recorded. Only a fetch failure that outlasts the backoff is one.
   - The `retryBoltPush` sentence ("a held write lock defers only once the fetch succeeded") is accurate.

2. **LOW**, F3/F4, the `## Timings` table in `_lym/landing/summary.md`: the column is headed "Step, run first", but the notify row was never run first.
   - The temporary test always ran notify third, after the commit and the board copy.
   - In the queued pass on the base code, notify ran after the 10 s hold had been released, as the 7 s first step used up the rest of it. Its "Before" figure was therefore not taken under the held lock.
   - The sentence "Each lock-taking step was run first in one pass" is right. The notify row needs to say it ran last, with no lock held on the base code.

Nothing else broke:
- **F1:** `FieldMergeFetch` has no other rule reader. The network-free scan of the other weft write-lock holders found no fetch or push in the spans read. It was a keyword grep over parts of those files, not a full audit.
- **F6 and F8:** I built no case where the hook bound, the cleanup order or the polling makes the new tests wrong.

Tool calls:
- A grep of the other weft write-lock holders for fetch and push calls. My context held only their lock lines, not the bodies.
- A grep of the `HoldRecordsWriteLock` callers. My context did not show who holds the exported lock.
