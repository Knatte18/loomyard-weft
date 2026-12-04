No findings.

Case tried: the moved `scenarioEnv(t)` cleanups land in the wrong order against the other teardown steps, or the teardown needs the env dirs.

- Cleanup order is correct: `loggedInAccountEnv` calls `t.TempDir()` twice on the scenario's `t`, and in all four scenarios `env` is created after `newWiredPairFixture` and before `registerBootstrapTeardown`, so last-in-first-out removal runs the kills, the fixture-process wait, the env temp dirs, then the fixture's hub dirs.
- The teardown does not need `env`: its cleanups (`smoke_test.go:93-106`) use only `loc`, `worktree` and the reed engine.
- The runs-strand scenario holds up: its inline `scenarioEnv(t)` is now `env`, created once on the same `t`.
- No call site was missed: the only other `scenarioEnv` call is its definition.

Tool calls (1 of 6):
1. `grep -rn -A25 "func loggedInAccountEnv" internal/loomcli/`: my context did not hold `smoke_helpers_test.go`.

I created no throwaway repositories.
