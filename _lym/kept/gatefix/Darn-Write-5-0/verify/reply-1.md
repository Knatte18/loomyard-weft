Fixed: `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` (commit `fix: nested start in the agent policy test reads the login the session holds`).

The nested start was refused because its `login_file` placeholder named the test's real login file under a `t.TempDir` home.
The session's private `/tmp` hides that path, so the lstat failed.
The test now gives the nested start the stand-in login inside the session's account directory, which the session's grants reach.
No assertion changed.
The `.claude` skip and the private-home notes in the refusal text are notices, not causes.

Re-ran `lym gate test --gate darn-write ./internal/tenting`: tier1 passed (109 passed, 0 failed, 0 skipped).

Left: nothing.
Worktree is clean.
