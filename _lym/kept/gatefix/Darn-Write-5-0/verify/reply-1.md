Fixed every failure the report lists, in commit `5335345dd`.

- Cause: the recorded tmux sessions still held the status-bar commands with the earlier autonomy names, so the replay could not answer the new ones.
- Fix: recorded the three files in `internal/testkit/tmuxrec/testdata/` again from real tmux, with `TestRecordings_RealTmux`. No source code or test assertion changed.
- Cleared by this: `TestPRReview_Session`, `TestPRReview_Call` and `TestPRReview_Wait` in `internal/landingshed`, and the same cause in `internal/loomcli` (`TestNoticeFamily_OverAPairHub`) and `internal/testkit/tmuxrec` (`TestRecordings_Replay`), which the full log shows.

`lym gate test --gate darn-write` then passed: tier1 ran 39449 tests with 0 failed, and tier5 had an empty scope.
That gate lints no comments, and this commit changes none.

Nothing left unfixed.
