```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fixer's change set (F1–F3) against its surroundings.

1. **LOW**: the new `tellRefusal` doc sentence, "A post that keeps failing warns once, until a post or a read of the run succeeds" (`internal/beamcli/dobbydeps.go`, F1), states a bound the code does not hold in one interleaving.
   - The post runs unlocked, and `s.failedPosts.Fail(...)` runs after the `s.told[slug] == &line` block has unlocked, whether or not this post's episode still stands.
   - If a successful read lands during a failing post, its `failedPosts.Recover` runs first and the stale `Fail` then opens a new episode.
   - That episode outlives the successful read, so the next refusal's failed post logs at Debug instead of Warn.
   - The sibling `told` handling guards this case explicitly ("A successful read during the post may have ended this episode…"), but the failure episode has no such guard.
   - A fix would be to call `Fail` only inside that `if s.told[slug] == &line` block.
   - I did not check whether two stamps of one run can run concurrently in production; the type claims it is safe for concurrent use.

I found no other disagreement. The `runAutonomyStamps` type doc, the `beamcli` package doc, the landing summary's "What changes", "Design decisions" and "Tests" sections, and the listing test's doc comment agree with the changed code.

Tool calls:
- One `git grep` for other descriptions of the refused-autonomy and run-listing behaviour: my context held only a grep scoped to `internal/beamcli`, `docs` and a few files. It showed no stale twin.
