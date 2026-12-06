---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer-report, code round 1

## Changes

Commits, in order:

- `farmlisten: fix F2` — `TestRunToolchainAdmission` in `internal/farmlisten/run_test.go`.
  A stand-in farm whose Hello holds the provisioned toolchain and a second one grants each lease and records each run request.
  Three rows: a run naming the held toolchain reaches the farm with it, a run naming none gets the provisioned one,
  and a run naming a third version is refused with the provisioned version named.
  `connectFarm` now delegates to a new `connectFarmHolding` that puts toolchains in the Hello.
- `farmserve: fix F3` — `removeItem` in `internal/farmserve/trim.go` returns the marker's `os.Remove` error, unless it is `fs.ErrNotExist`,
  before it removes the listed wheels.
  No test added: the finding is not a coverage gap.
- `farmlisten: fix F1, F4, F5, F6` — one commit, since the four findings chain through shared files.
  - F1: `TestReachedWheels` gains a `lock` field for inline lock text and a row over `extrasLock`
    (project dependency, optional group, dev group, an asked and an unasked extra).
  - F4: `pythonTagFits` in `internal/farmlisten/uvlock.go` accepts a `pyNM` tag of the target's major version and no newer minor,
    through a new `minorNoNewer` that the `cpNM` branch shares.
    `fittingWheel`'s doc comment and `docs/python-hub.md` name it.
    Rows added: `py38-none-any` fits CPython 3.12, `py313-none-any` does not.
  - F5: `docs/gate-farm.md`, `docs/python-hub.md` and the two `internal/lymdirs/dirs.go` comments say the gate call fetches the wheels.
  - F6: `_lym/landing/summary.md` names the marker `held/<normalized name>/<version>/<cpXY>`.
    The summary also changed for F4 (tag list) and F5 (who fetches).
    It sits under `_lym` and is not committed; `lym loom validate-description` reports ok.
- `farmlisten: fix F1, F2, F4 — wrap the comments the comment lint refused` — the first three commits went in before I ran
  `lym loom lint-comments` to its end, and it refused six comment wraps; this commit rewraps them, and the lint now reports ok.

Red-checks, each by breaking the code in the working tree, running `lym gate test --tier 0 ./internal/farmlisten`, and restoring it:

- `TestRunToolchainAdmission/ARunNamingAToolchainTheFarmHoldsKeepsIt`: `if !held {` in `socket.go` changed to `if true {`.
  It failed: the farm's run request named the provisioned toolchain, not the held one.
- `TestReachedWheels/TheProjectsGroupsAndAnAskedExtraAreReachedAndAnUnaskedExtraIsNot`, three breaks, each failed it:
  dropping `DevDependencies` from the project's groups lost `devtool==1.0.0`;
  iterating `edge.Extra[:0]` lost `askedpkg==1.0.0`;
  iterating every optional group of the package instead of `edge.Extra` added `unaskedpkg==1.0.0`.
- `TestReachedWheels/APy38WheelFitsACPython312`: the `py` branch of `pythonTagFits` disabled with `&& false`.
  It failed with "no wheel for CPython 3.12.7".
- Every break was restored, and `git status` and `git diff` were empty afterwards.
- `APy313WheelDoesNotFitACPython312` was not red-checked on its own: it pins the bound that already held before the change.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
