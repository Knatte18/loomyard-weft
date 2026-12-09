```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for consistency with its surroundings.

**MEDIUM — `internal/gitrepo/doc.go:66-71`.** The package doc still limits the push round to plain pushes.
- It reads "A plain push, as Push, PushBranch, PushCommit and PushRebaseFree make, goes out in the repository's push round."
- F6 moved `PushTag`, `DeleteRemoteBranch`, `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased` into the round too.
- The edited `push.go:3` header and `pushround.go:1-2` now say every push goes out in the round, so the package doc disagrees with them.
- F6 also changed what a reader of doc.go can rely on. The doc says nothing of the leased-update and leased-delete bullet at line 72 going out in the round, and nothing of the lease carried per request.
- Fix: widen the bullet to name the tag push, remote-branch delete and leased update or delete.

**LOW — `internal/fabricengine/archive.go:25`.** The comment says "a plain push's shorter schedule would fail the teardown."
- The teardown's `PushTag` now goes through the round, and the pause gate now applies to it.
- The comment's retry-schedule point probably still holds, since `pushInRound` has no retry of its own. I did not read the surrounding lines.
- If that comment or its neighbours say the tag push "takes no lock" or "goes alone", they are stale. I could not tell without reading further.

**No findings** on the other twins I checked:
- `pushBatch`, `pushRequests` and `answerQueuedPush` agree with their docs.
- `pushInRound`'s callers all pass the new `lease` argument.
- `awaitInterval`'s docs, `nextRound`, `recordAttempt` and the `Run` doc agree with each other.
- The three pattern edits match the code.

I created no throwaway repositories.

Tool calls made:
1. A recursive grep for "plain push", "push round" and similar across the non-test `.go` and `.md` files. My context had no view of text outside the changed files.
2. A read of `internal/gitrepo/doc.go` lines 58-73, to confirm the stale wording quoted above. Its content was not in my context.
