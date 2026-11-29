I reran each set-shaped finding's search to check the fix covers every member.

Findings I left unchecked: F1, F5, F6, F7, F8, F11, F12 and F13. None of them rests on a search set, or I had no calls left to rerun them.

What the reruns found for the rest:

- **F2:** `pattern/PATTERN-run-fsm.md:65` is the only background that names the moved tests. Covered.
- **F4:** `statusJSON` appears at `takeoverrun_integration_test.go:45` (the fixture), `:218` and `:226` (the conflict row). Card 4 covers all three.
- **F14:** the readers are called at `pairteardown/handover.go:239` and `:308`, at `adoptcli/deps.go:70`, and in `TestOriginRunStatus` (`takeoverrun_integration_test.go:351, 362, 373`). Card 4 lists all of them for editing. Covered.
- **F10:** the recovery test's comments that name `concludeMergeSides` (`mergein_recovery_integration_test.go:99, 256, 453`) sit in tests card 11 already renames. Covered.

Findings:

- **LOW**, card 10, F9's fix (the comment that names the deleted functions). F9's set is the comments that name functions card 10 deletes, and the fix covers only the lock-wait test. The doc of `syncedToUpstreamReason` at `internal/fabricengine/mergeguards.go:201` says "syncSideBeforeMerge fetches and re-decides the same predicate after that fetch", and card 10 deletes `syncSideBeforeMerge`. Card 9 lists `syncedToUpstreamReason` for editing, but no card renames that sentence, so it goes stale.
- **LOW**, card 11, F10's fix (the list of comments to rename at line 136). F10's set is the comments that name the conclude function card 11 deletes. Two doc comments are missing from the list, and both move into `fabriccore.MergeRecord` under card 9:
  - `mergestate.go:42` ("mergeAttemptIncompleteReason refuses a resume on an empty WeftOutcome") names `mergeAttemptIncompleteReason`.
  - `mergestate.go:87` ("which concludeMergeSides writes as each side lands") names `concludeMergeSides`.

  Card 11 deletes both functions, and no card rewrites these comments, so the core's type would name engine functions that no longer exist.

Tool calls:
1. Grepped `pattern`, `docs` and `internal` for the moved takeover test names. This is F2's search, and my context lacked the repository-wide result.
2. Grepped for the functions card 10 deletes (F9's set), which my context lacked.
3. Grepped for the functions card 11 deletes (F3 and F10's set), which my context lacked.
4. Grepped for the shed uses in the takeover test and for every caller of the two readers (F4 and F14's sets). My context held only parts of these.
5. Grepped for the symbols cards 5, 6 and 8 delete, to find callers outside their files. My context lacked this.
6. Read which test or function owns each stale comment, in `mergein_recovery_integration_test.go`, `mergeguards.go:196-204` and `mergestate.go:38-44, 84-90`, to tell whether card 9, 10 or 11 already covers it.
