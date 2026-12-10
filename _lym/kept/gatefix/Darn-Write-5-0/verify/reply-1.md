# Gate fix reply

## Fixed

- `internal/claudecli.TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` (`operator_test.go:108`):
  `lym claude login` run outside a worktree printed the warning that `shuttle.tenting` could not be read,
  because `operatorLaunchInTenter` loaded the shuttle config over empty config dirs, which configengine refuses.
  At a nil location there are no layers that could turn the switch on, so it now keeps its default, off,
  and returns the launch unchanged without reading config or warning.
  Commit: `fix: start lym claude outside a worktree without a tenting-switch warning`.

## Verification

- `lym gate test --gate darn-write`: tier1 and tier0 pass (3418 passed, 0 failed in tier1).
- `lym loom lint-comments --base 5d260dfc8a751f22e63504eca504d05618cf799a`: ok.

## Left

None. The worktree is clean.
