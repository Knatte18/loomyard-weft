```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points (lens code-scope).

**Goal points** (the record has no `Added after Discussion` entries)

- G1: refuse the push of a task branch whose unpushed commits add a path `internal/secretpath` or `fabric.secret_paths` matches, for every recipe, also when a later commit deletes the file.
- G2: the refusal names the commit and the file.
- G3: the refusal stops the run for its parent.
- G4: reuse the matcher and the kept read of added paths.
- G5: the batch's own check goes where the push check covers it.
- G6: one test through an existing push flow is enough.
- G7: cover agents' plain `git push`, or report to the parent that it stays open.

**Changes to goal points**

| Change | Traces to |
|---|---|
| `judgeSecrets`, `SendLimit`, `CheckedTip`, `readUnpushed`, `unpublishedSecretCommits` | G1 |
| `PushFailureSecretFile`, `SecretFileError`, `SecretFileWayForward`, the `FailedPushWayForward` case | G2 |
| `pauseOnSecretFile`, its calls in `pusherDeps` and `pushPastStop` | G3 |
| Rescue, owner archive tag, owed tip and `resetUnnamedTip` checks | G1: each sends the same task-branch commits to origin another way |
| The prime's code branch is checked too | G1: a landing would otherwise publish the task's commits; disclosed in the change description |
| `AddedFilesInCommits` replaced by `AddedPaths` | G4: the read had to return commits (G2). Counting files added in a merge commit is a widening that G1's "commits add a path" covers |
| `describeSecretHits` moved to `fabriccore`; `secretpath.Describe` and `LoadSecretPathMatcher` deleted | forced by G2 and G5 |
| Weaver check, `secret_file` outcome, `SecretPaths` seam, their tests and fixtures removed | G5 |
| `implementer-spec.md` line, `template.yaml` comment, package docs, three `pattern/` files | forced by G1, G3 and G5 |
| `gitrepoboundary_test.go` pin, `filelength_test.go` ratchet | forced by G4 and G5 |
| Rows in the push table test, `TestPushSide`, `TestPrePushCheckGuard`, `TestPusherDeps`, `TestLocalWrites` | G6 |

No change traces to nothing.

**Goal points to changes**

- G1: built for the pair push, detached push, parent and prime tips, rescue, owner archive and hand-over. Not built for two archive-tag pushes (findings 1 and 2).
- G2: built.
- G3: built for the pusher only (finding 3).
- G4, G5, G6: built.
- G7: not covered in code. The change description's "Left open" and `PATTERN-fabric-boundary.md` both state that it stays open. I saw no message to the parent, so the handler should relay it (finding 4).

**Findings**

1. **MEDIUM, scope**, `internal/fabriccore/taskbranchdiscard.go:107`. Discarding a task branch pushes an archive tag of its local tip to the code origin with no secret-file check.
   - After a refused push, cancelling the run with a discard publishes the same commits, which defeats G1.
   - Evidence: `DiscardOriginRule` lists `ActionTagPush` with `StoreCode` and `facts.LocalTip`. `runTagPush` (`internal/fabricengine/runners.go:608`) calls `pushArchiveTag` directly.
   - `OwedTagPushes` in `internal/fabriccore/teardownchild.go` pushes leftover code tags the same way.
   - The change description does not list this route as open.

2. **LOW, scope**, `internal/fabriccore/handover.go:236`. The hand-over's owner archive tag of the parent's code tip is pushed unchecked.
   - The change description says "an owner archive tag of the code side" is refused.
   - Evidence: `runOwnerTag` in `internal/fabricengine/handover.go` calls `createTagAt` and then `pushArchiveTag`, with no `refuseSecretFiles`.
   - The gap is narrow. The pair's own archive runs first and is checked, so mainly a file added in the parent's merge commit gets through.

3. **MEDIUM, scope**, `internal/loomcli/pusher.go:340`. Only a push made by the pair's pusher pauses the run on a refusal, while G3 asks that the refusal stop the run.
   - Pushes through `PushTask` and `pullRequestRecordCommitter` (`internal/loomcli/landingdeps.go:545` and `:595`) go through `guardedPush`, which never calls `pauseOnSecretFile` (`internal/loomcli/prepush.go:299`).
   - They return the error to their row and leave a failed-push record and notice. I did not trace whether the row then stops for the parent.
   - The change description names only `lym fabric push` by hand as not pausing.

4. **LOW, decision**, `_lym/landing/summary.md`, "Left open". G7's second branch asks for a report to the parent that plain `git push` stays open. The gap is documented, but I saw no evidence that the parent was told. The fix is to defer it to the run's parent, with no code change.

**Tool calls:** none. No throwaway repository was created.
