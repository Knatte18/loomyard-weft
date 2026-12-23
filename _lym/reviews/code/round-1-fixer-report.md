---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A passing guard run takes its passed tests off the record as proposed, but a test is matched by the exact import path of the recorded directory (the nearest go.mod's module plus the directory), not by the import path ending in that directory. The suffix rule never matches a module's root directory `.`, and it drops a test for a same-named pass in another package whose path ends the same way."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Once F1 lands, the list is no longer what the latest verify call did not run. The reviewer's source line, and the writer's prompt and comments beside it, call it the tests a passing verify call left unrun and no later one ran."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, Code-Review round 1

## What changed

- F1, F3, F4, F6, F7 (`9be51b78f`), then the self-check's fix (`d463859c8`):
  - `gateslot.WithoutPassedTests` and `verifytree.DropRunTests` take passed tests off the unrun list.
    `gatecli/cardtiers.go` and the new function share the line's fixed words.
  - `NewVerifyGate` drops them when `recordsUnrun` is false.
  - `passedVerify` replaces the record only when the log names unrun tests, and otherwise drops the passed ones.
  - The Describe reviewer is given `{{.unrun_tests}}`, has a check for a listed test the description leaves out,
    and checks that a figure's command reached the changed code.
  - Comments, package docs, `docs/overview.md` and the writer's prompt state the new record.
- F5 (`3f450d9f4`): `wiringfamily_pairhub_test.go` asserts that `DescribeTable` carries the record.
  The assertion is in the existing step `LandingSeamsFillForASamplerRecipe`, since a new subtest put the package
  over its test count.
  The pair hub needed its stencils seeded.
- F2 (`de9227195`): the retro's preamble and index entry say proposal 2 is done.

Facts the review left unverified:

- The farm log prints passing top-level tests as column-0 `--- PASS` lines.
- The pair hub satisfies `describeTable`'s other reads once the stencils are seeded.

Red checks, each through `lym gate test --upto 1`, with the break restored afterwards:

- Guard gate with the drop replaced by a no-op: `TestVerifyGate_Flow` failed, the list still naming `TestLate`.
- `passedVerify` given an empty log path: `TestRun/VerifyThatPassesOnRerun…` failed with an empty list (F6),
  and `TestRun/VerifyFailureSpawnsOneFixer…` failed with both tests still listed (F3's drop).
- `UnrunTests` emptied in `describeTable`: `TestWiring_…/LandingSeamsFillForASamplerRecipe` got `none`.
- Passed tests matched across two packages instead of the recorded one: `TestVerifyGate_Flow` failed with an empty list,
  and `TestRun/VerifyFailureSpawnsOneFixer…` failed too.

The last gate calls, `lym gate test --upto 1` and `--guards` over the changed packages, passed.

## Self-check

- fix-code-correctness, LOW, a root-package test is never taken off the list: fixed (`d463859c8`, exact import path).
- fix-code-correctness, LOW, the suffix match drops a test on another package's pass: fixed (same change).
- fix-code-consistency, MEDIUM, the new wording promises more than the record holds: fixed (same commit).
- fix-code-consistency, LOW, a root directory's tests stay listed: fixed (same change as above).
- fix-proposal, MEDIUM, F1's suffix rule does not identify the package: fixed (same change).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
