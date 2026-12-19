No code fix made: the report lists no test failure, and there is no commit. The worktree is clean.

**Left: the guard pass stopped at tier1 for lack of a host.**
The call's host is farm, and no listed peer can take tier1.
The peer septim runs lym build `f0f8dc96c44b`, this hub runs `db05ed9faf4e`, and this machine holds no verified release.
The report's log also shows the farm listener draining because the lym binary was replaced.
No change to the repository can clear this.

- `lym gate test --gate darn-guards`, re-run: fails with the same error, so its tier1 tests have not run.
  Its guard tier0 pass is carried from the earlier run of this tree, and that run shows 111 passed, 0 failed.
- `lym gate test --gate darn-write`: reports no failure.
  Every tier it ran or carried is from an earlier pass of this tree or has an empty scope.

**Way forward, for the operator**, as the error words it: wait until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine.
The other route is installing the newer `lym` on septim with the peer setup script that `lym peer start` writes, from a shell outside any lym session.
Then re-run `lym gate test --gate darn-guards`.
