# Fixing code review round 1: the proposed test for F1 passed without the fix

The review's extension of the nested-start test kept the session owner the existing test passes, the worktree, for both starts.
The fallback directory of the nested start was then the session's own `TMPDIR`, so the test passed with the fix disabled.
Only the red check showed it. The test now gives the nested start an owner of its own, as a real gate call has.
