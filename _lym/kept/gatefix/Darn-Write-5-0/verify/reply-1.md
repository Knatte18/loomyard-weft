# Gate fixer reply

Fixed: nothing. No source change, no commit.

Left: the listed failure, `no listed peer can take tier0`.
The farm on septim runs lym build `db05ed9faf4e`, this hub runs `78a670ff7418`, and this machine holds no verified release.
Nothing in this worktree's source changes that.

- `lym gate test --gate darn-guards` still fails with the same refusal.
  The guards did not all run, so their result is unknown.
- `lym gate test --gate darn-write` stops on the same refusal, for tier5.
  Tier1 passed by carry from an earlier run of this tree, and tier5 did not run.

Way forward, for the operator or `ly:orch`, as the refusal names it:
have the farm offer a release this machine installs, have a newer signed release reach the farm machine,
or have the operator install their newer `lym` there with the peer setup script that `lym peer start` writes.
Then run the gate again.
