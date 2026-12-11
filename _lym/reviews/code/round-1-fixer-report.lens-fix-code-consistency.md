```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency self-check of the F1, F2, F4, F5 and F6 changes.

Findings whose set I left unchecked: none.

1. **MEDIUM**: `internal/boardserve/run.go:113-116` and `internal/boardserve/doc.go:42-44` (F6 inserted sentence).
   The new sentence sits between the close-on-bound sentence and "Only then does it release the lock". "Only then" now follows "A handler still running then … may outlive the lock's release", so it reads as releasing only after that handler outlives the release.
   Evidence: `run.go:114-116` reads "Once ShutdownBound passes … / A handler still running then … may outlive the lock's release. / Only then does it release the lock…".
   Fix: move the new sentence after the "Only then" sentence in both places.

2. **LOW**: `internal/boardengine/doc.go:441`, a sibling of F2's replay-check docs that was left unchanged.
   It says "The Bolt replayer admits an entry through the run lock and the kind and label checks only, never the promotion rule." The replayer also runs the dependency checks, the slug rule on adds, and now the project rule on removals and project kind changes.
   Evidence: the Replay section of the same file and the `replay.go` header list these checks. The "only" was already inaccurate before this round, and the F2 change widens the gap.

3. **LOW**: `internal/boardcli/serveopen.go:78`, the twin of F6's docs in the verb's help text.
   It says "The server exits, finishing the requests in flight, when its binary is replaced…" and mentions neither the shutdown bound nor a handler that outlives the lock release.

Checked and in agreement:
- The research outcome has no other copy to update.
- No other doc says a slug stored before the file-name rule keeps taking writes. `slugrule.go:16` is about the pair slug rule.
- The new `replayStep` type does not collide with the one in `boltreplay_integration_test.go`, which is in package `boardengine_test`.

I created no throwaway repositories.

Tool calls:
1. grep for `bug-hunt-fabric` across the repo, for F1's set; my context held only the two files the review named.
2. grep for replay-check and removal-rule wording, for F2/F4's set; my context lacked the other files.
3. grep for stored-slug and lock-release wording, for F5/F6's sets; my context lacked the other sites.
4. grep for the `replayStep` and `dropReferences` declarations and package clauses; my context did not show the integration test.
