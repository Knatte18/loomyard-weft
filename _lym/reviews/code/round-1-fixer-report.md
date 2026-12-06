---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`internal/farmwire/route_enforcement_test.go`, commit `e2cd2bdb5`): `TestFarmRunRoute` now also asserts that `farmserve.DefaultMountSteps().OwnedCopies` holds `/etc/ssh/ssh_config.d`, and its doc comment says so.
  Red-checked: with `OwnedCopies: nil` in `internal/farmserve/launch.go`, `lym gate test ./internal/farmwire --tier 0 -- -run TestFarmRunRoute` ran and failed at `route_enforcement_test.go:54` with `owned copies []`.
  I restored `launch.go`, and `git diff` was empty.
- F2 (`internal/farmserve/namespace_linux.go`, commit `8c5fa5202`): the `maskSize` comment now covers a tmpfs over a masked path or an owned copy.
- F3 (`internal/farmserve/namespace_linux.go`, commit `8c5fa5202`): `coverWithOwnedCopy` logs a `logger.Warn` line before each of the two `continue` statements and still skips the entry.
- Comment reflow (commit `3772f6f15`): the F1 and F2 comments were reflowed to satisfy `lym loom lint-comments`.
- Self-check follow-ups (commit `1b2373d6b`):
  - The stat failure and the non-regular case in `coverWithOwnedCopy` now log separately, so a subdirectory logs its mode and not `error=<nil>`.
  - The file header of `route_enforcement_test.go` now names the owned copy.

The F1 commit began as part of the F2/F3 commit; I split it before pushing anything, since the findings share no changed file.
Tier0 for `./internal/farmwire` and `./internal/farmserve` passes after the last commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the `route_enforcement_test.go` file header still said the farm runner masks only /run. Fixed.
- fix-proposal: LOW, the first `Warn` logged `error=<nil>` for a non-regular entry. Fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
