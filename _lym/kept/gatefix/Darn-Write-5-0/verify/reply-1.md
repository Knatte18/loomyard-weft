Both listed failures are fixed, in one `fix:` commit:

- `TestNoticeFamily_OverAPairHub/PRReviewGateFailureMail/ARefusalIsMailedOncePerHeadAndAClearedMailedHeadIsGatedAndMailedAgain`
- `TestNoticeFamily_OverAPairHub/PRReviewGateFailureMail/AMailCreelRefusesHaltsAndRecordsNoMailedHead`

Cause: the tmux recordings under `internal/testkit/tmuxrec/testdata` still held the status bar formats from before the auto toggle got its third value.
I regenerated all three from real tmux with `TestRecordings_RealTmux -tmuxrec.write testdata`.
No test code or assertion changed.

`TestNoticeFamily_OverAPairHub` passes, and `lym gate test --gate darn-write` exits 0.
That gate ran no tier5 test and linted no comments.
The fix touches only recorded JSON.
