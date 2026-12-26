```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round 1 change set.

Unchecked sets: none.

Findings:

1. **MEDIUM**: `internal/gitrepo/doc.go`, the push round bullet. The inserted sentence makes the next "It" refer to `PushArgs`.
   - The bullet now reads "PushArgs, the push by git's own arguments, takes no part in a round." and then "It passes the pause gate before it takes the round lock."
   - That says `PushArgs` takes the round lock, which contradicts the sentence before it and `handpush.go`, which takes no round lock.
   - Before the edit, "It" meant a push that goes out in a round. Moving the `PushArgs` sentence to the end of the bullet, or naming the subject in the next sentence, fixes it.

2. **LOW**: the `AbandonSeededClone` docstring in `internal/fabricengine/clone.go` is stale.
   - It says it "recovers from a SingleRepo clone that fails after CloneHub and before PushCloneBoard".
   - The F16 fix now also calls it from inside `PushCloneBoard`, when `refuseSecretSeed` returns an error.

Tool calls (5 of 6, no throwaway repositories created):
- Grep of `contracts`, `docs`, `pattern` and `internal` for the fixture key, `git-push` and the secret check wording: my context did not show these sibling texts.
- Grep of `pattern`, `docs` and `contracts` for the retired function and push wording: same reason.
- Spans of `PATTERN-gitrepo-client-boundary.md`, `internal/fabriccli/doc.go` and `internal/shellguard/doc.go`, plus a grep for lock and push round wording: these were not in context.
- Grep for the users of the archive tag push and of `holdsPublishableCommit`: needed to cover the F5 set.
- Grep for `OwedTagPushes` and `LocalTags`: needed to confirm that the cleanup owed-tag push also reads the filtered tags (it does).
