---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The positive case is merged into the existing sibling subtest instead of added beside it, which the fix key allows, so one holding gate serves both checks. The helper env is helperDescendantEnv, read by the holding stand-in, which starts `test ./nested` in the gate role as its own child."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: The proposed one-line text runs past the 120-character comment limit that lym loom lint-comments enforces, so the same rule is stated in two sentences.
  - id: F5
    disposition: fixed-differently
    reason: The proposed one-line text runs past the 120-character comment limit that lym loom lint-comments enforces, so the same rule is stated in two sentences.
---

## Changes

- **F1** (`3ec5700b5`): the outcome of `docs/research/bug-hunt-gate.md`'s preamble and of its index entry in `docs/research/README.md` now names the five fixed faults and keeps the `open` opening; `status: open` is unchanged.
- **F2** (`78c6c6501`, fixed differently): in `internal/gatecli/test_integration_test.go`, the subtest is renamed `a held slot is inherited by a descendant of its holder and by no other call`.
  Its holding gate now also carries `helperDescendantEnv`.
  Under that env the holding stand-in starts `test ./nested` in the gate role as its own child, through the new `startDescendantGate`, with the gate env it received and its own record file.
  The subtest asserts that the descendant's tier saw `Slot == held.Slot`, then runs the sibling checks as before.
  The unverified fact holds: the stand-in starts the gate role with the env the gate passed it (`run.go:235` builds the tier env from `os.Environ()`), and the subtest passed at tier1.
  Red-checked: with `exe.inherited = false` forced at `internal/gatecli/run.go:212`, the subtest failed at test_integration_test.go:1323, where the descendant got `slot-2.lock` instead of the held `slot-1.lock`, and at :1327, where two holders were listed. The break was restored and `git diff` was empty.
- **F3** (`0bf501980`): the `gatecli` doc's Bound lines now say the hold spans the build step and, when that build crashed, its one rerun after the rerun delay, with each build run under its own `gate.build.timeout_min`.
- **F4** (`8e8fb1cbb`, fixed differently): `acquireSlot`'s doc now reads "The pool reports whether this process or an ancestor of it holds the run's InheritedSlot. A run whose slot is so held takes that slot and acquires none."
- **F5** (`1e8923122`, fixed differently): `PlacementFacts.InheritedSlot`'s doc now reads "InheritedSlot is whether the call's environment names a held slot of the hub's pool. It is true only when the holder is the call's own process or an ancestor of it."

Gates: tier1 `./internal/gatecli` filtered to the subtest passed, and tier0 over `./cmd/lym ./internal/gatecore ./internal/driftengine ./internal/gatecli` passed. `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
