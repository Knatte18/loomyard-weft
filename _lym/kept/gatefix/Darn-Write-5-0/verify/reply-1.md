# Gate fix reply

`lym gate test --gate darn-write` passes after these commits, and nothing listed is left.

## From the report

- Every listed wrapped break and over-long line is rewritten as one sentence per line (`fix: wrap window placement comments at sentence boundaries`).

## Found once the tests ran

- `TestArmWindowVerb_NamesNoScriptForAWorktreeThatDoesNotResolve` exited 1 on the cwd anchor gate:
  `arm-window` was missing from the verbs that skip the reed pre-run's engine resolution.
  Added it in `internal/reedcli/cli.go`, with the comments that list those verbs.
- `TestFlow_ArmDesktop/AFailedArmIsReturned`: the fake arm call returned a plugin name together with its error,
  which the real runner never does.
  The fake in `internal/kwinplace/flow_test.go` now returns no plugin on error.
  The assertion is unchanged.
- The same `arm-window` test, once past the pre-run, did not reach "the worktree does not resolve":
  its fixture was a bare temp dir, and `lymcwd.NamedWorktree` needs no worktree to exist.
  The fixture is now a hub pair whose recorded anchor is unusable.
  The assertions are unchanged.

## Worth knowing

- A worktree name that merely does not exist still resolves in `arm-window`.
  It then fails later, with the "window's desktop was not set before its launch" warning, and the envelope names no script.
  The subject of commit `e7e28c186` speaks of an "unknown worktree"; the test covers the unresolvable one.
