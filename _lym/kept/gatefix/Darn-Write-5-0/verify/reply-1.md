Fixed every failure in the report: six comment lines that wrapped mid-sentence or ran past 120 characters.

- `internal/gateslot/runlog.go`: the `leakedProcessOpen` comment, the `leakedOutsideAnyTest` comment and the `TierRunFailures` comment are now one sentence per line.
- `internal/gateslot/tiers.go`: the `tierCallWords` comment is split into two sentences.
- `internal/landingshed/doc.go`: the over-long line is split at the clause boundary before "since repaired".
- `internal/landingshed/finalize.go`: the `endSpent` comment line is split at the clause boundary before "and leaves".

`lym gate test --gate darn-write` ran tier1 (1501 passed, 0 failed) and the tier0 guards (176 passed, 0 failed).
The fix is committed as `fix: break wrapped and over-long comment lines at sentence and clause boundaries`, and the worktree is clean.
Nothing was left unfixed.
