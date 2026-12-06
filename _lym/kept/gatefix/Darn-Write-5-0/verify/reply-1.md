Fixed `TestCompletionSignal_NegativeVerdictReturnSites`.

The setup-screen case added to `checkLivenessTick` returns `OutcomeDied` through `classifyDeadlineExpiry`.
That function consults `allOutputFilesExist`, so the site satisfies the invariant.
I raised the audited count for `checkLivenessTick [OutcomeDied]` from 3 to 4 in `internal/shuttleengine/completionsignal_enforcement_test.go` and added the site to its justification comment.
The tripwire's check is unchanged.

`lym gate test --gate darn-write` passed on tier1 and tier0 (the guard tier).
`lym loom lint-comments` reported nothing, and the worktree is clean.
No failure was left.
