```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (F1 batch-wide loss wording, F2 per-object cost wording).

no findings

- **F1:** the claim holds against `walk`. It adds the bits to all of `"$@"` before the loop and removes them only after it, so a kill in between leaves them on the whole batch. The single-path `opens` case is still covered by "on that path". `find` runs the `-exec {} +` batches one at a time, so "the whole batch under test" names a single batch.
- **F2:** the per-object cost holds for a user-owned read-only loose object: one `>>` open in `writes`, plus the batch's `chmod u+` and `chmod u-`. After a writable hit, the `break` only skips opens, so the stated cost is not exceeded. "Not a process of its own", dropped from that sentence, is still stated by the sentence before it in the `Check` doc.

No extra tool calls, and no throwaway repositories created.
