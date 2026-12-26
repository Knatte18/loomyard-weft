Fixed: `TestCall_Edits/a_resume_after_a_commit_on_a_detached_HEAD_hands_on` in `internal/shedarbiter/call_test.go`, all three reported lines.

The row's assertions did not fit a detached spawn:
they now compare the attempt's snapshot with the worktree the row spawned over (empty branch),
and assert that neither `IsAncestor` nor `CommitLog` is read, since a moved detached HEAD is refused before either.
Product code is unchanged.

`lym gate test ./internal/shedarbiter` and `lym gate test --gate darn-write` passed.
Nothing is left unfixed.
