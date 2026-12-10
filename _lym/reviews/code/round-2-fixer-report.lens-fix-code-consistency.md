```yaml
lens: fix-code-consistency
outcome: reported
```

Task: a consistency check of the F5 and F6 fix commits against the code, tests and docs around them.

Unchecked findings: none. I reran the search for both F5 and F6.

No findings.

- F5: I searched every `.go` and `.md` file outside the review records for the old test name. Nothing names `TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes` or `BackstopsADeadMover` any more, so both lines in `_lym/landing/summary.md` (the table row and the Design decisions line) were the whole set. The file header now matches the new test.
- F6: I compared every `internal/` entry in `fileLengthRatchet` with its file's current `wc -l`. They all match, `internal/landingshed/finalize.go` at 1705 included, so no other entry is stale.

Throwaway repositories created: none.

Tool calls:
- One grep plus a `wc -l` loop. My context did not have the repo-wide references to the old test name or the line counts of the other files in the ratchet.
