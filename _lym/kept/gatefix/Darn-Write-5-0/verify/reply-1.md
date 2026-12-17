Fixed `TestRunner_TentingChanged/ASwitchTurnedOnAfterTheLoadIsRead` in `internal/shuttleengine/tentingrestart_test.go`.
A restart into tenter now checks the hub's host git policy, and the test's fixture had no linked worktree and no installed policy.
The fixture now sets up both, and no assertion changed.

`lym gate test --gate darn-write` exits 0 and the comment lint is clean.
No failure was left.
