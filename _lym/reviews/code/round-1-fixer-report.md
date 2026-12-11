---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit `b4d1ccd55`): `runFarmAttempt` builds a local `boundFallback` that both dependency calls under `dependencyCtx` go through.
  The run's own language and every extra-language group now fall back with the bound's text once the deadline passes, instead of a warning and `continue`.
  Unverified fact checked: `splitMissingDependencies` puts a dependency with a non-empty `Language` into `extraGroups`, and `endedLease` gained a `missing` field that its `Answer` returns as `MissingDependencies`.
  `stalledTree` gained a `language` field: it stalls for that language only and sends an empty archive for every other.
  New row in `TestRunFarmAttemptJudgesOnTheCallersSide`: a lease missing a `dotnet` package, a tree that stalls only for `dotnet`, a 1ms bound, and `checkFallback` on the bound's text.
  Red-checked: with the loop's check removed, the gate ran the row and it failed at `farmattempt_test.go:151` with `fallback = ""`. The check was then restored.
- **F2** (commits `461ed39f7`, `fc247edd5`): `DependencySource.run` sets `cmd.WaitDelay` to a new constant, `toolchainWaitDelay` (5 s).
  An `exec.ErrWaitDelay`, which comes only after the program itself succeeded, is treated as success.
  The self-check found the same gap in `runToolchain` in `internal/farmlisten/provision.go`, which runs under the dependency deadline through the toolchain reader. It got the same change.
- **F3** (commits `b4d1ccd55`, `869a80c55`): `worktreeTree.Dependencies` sets `Client` to a package-level `dependencyFetchClient`.
  Its transport is a clone of `http.DefaultTransport` with `ResponseHeaderTimeout` set to `dependencyHeaderTimeout`. The client has no `Client.Timeout`.
  The self-check raised the bound from one minute to three, so that a caching proxy pulling a large file upstream is not cut off.
- Change description `_lym/landing/summary.md`:
  - The dependency section now covers the extra-language fallback, the pipe wait and the header bound.
  - The design decision about `DependencySource.Client` now describes the header-only timeout.
  - The tests bullet names both stall rows.
  - `lym loom validate-description` passes.
- Gate: tier 0 on `./internal/gatecli` and `./internal/farmlisten` passed after each round of edits.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: `runToolchain` in `provision.go` set no `WaitDelay`. Fixed as proposed in `fc247edd5`.
- fix-proposal, LOW: the one-minute header bound could fail a slow caching proxy. Fixed as proposed in `869a80c55` by raising it to three minutes.

## Disputed

None.

## Deferred

None.

## Rulings

None.
