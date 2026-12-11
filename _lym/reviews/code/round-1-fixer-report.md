---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer report, round 1

F3 and F8 are `decision`-class findings held by the parent, so they are not in this report.

## Changes

Each commit lints clean with `lym loom lint-comments --base aab74a8da414e0f2721a0cea6fc968d7f09d5fd5`, the merge base with `main`.

- **F1, F2** (commit `9e381438e`, `internal/loomcli`):
  - `websterRunResult` in `brokerrun.go` sets `RunResult.GateVerdict` to `pass` or `fail` from `websterengine.RunResult.Gate.Passed`, and leaves it empty when `Gate` is nil.
  - The loom step and arbiter envelopes hold no verdict field I could verify, so their verdict stays in `Answer`, as the review's alternative allows.
  - `requireTentedRelaunch` arms through `armForRecipe(location, "start", false)`, which calls the new `armServing` in `arm.go` with the loom-only recipe refusals off. `arm` keeps them on.
  - Tests: `TestWebsterRunResult_RecordsTheGateVerdict` (tier 0) and `TestBrokerRunCmd_RelaunchesInAPairOfAnyRecipe` (tier 1, a pair seeded with the batten recipe).
  - Red-checked `TestWebsterRunResult_RecordsTheGateVerdict`: with the pass assignment removed, the `GatePassed` row failed.
  - Red-checked `TestBrokerRunCmd_RelaunchesInAPairOfAnyRecipe`: with `requireTentedRelaunch` armed with `true`, it failed on the "is not a loom recipe" refusal.
  - Both breaks were restored, and `git diff` was empty after.
- **F4** (`7affd6c61`): `brokeredRuns` logs an unreadable `result.json` at Warn and leaves that run out, instead of failing every verb.
- **F5** (`39e4a8a4b`): `spawnRunner` calls `shuttleRunRoot` before the run directory is made and the runner started.
- **F6** (`76d290b93`): `list` logs a `runDirOf` error at Warn and leaves that strand's `RunDir` empty.
- **F7** (`0dd219369`):
  - `checkSpecRequest` refuses a non-empty `DisplayAnchor` that is none of `render.AnchorOwnWindow`, `render.AnchorOverview` and `render.AnchorHidden`, with `RuleSpecField`.
  - Test: the row `UnknownDisplayAnchorRefused` in `TestDecide`.
  - Red-checked: with the check disabled, `TestDecide` failed. Restored, and `git diff` was empty after.
- **F9** (`67e1b1dbf`): `doc.go` and the `internal/strandbroker` line of `docs/overview.md` scope the no-I/O claim to the rules and name the handler as the shell that does I/O.
- **F10** (`53e7b476b`): `runAndSync` in `webstercli/run.go` holds the run, sync and error composition, and both the `run` verb's `RunE` and `RunAndSync` call it. The verb keeps its output and exit handling.

Gate: `lym gate test` tier 0 passed for `internal/loomcli`, `internal/strandbroker` and `internal/webstercli`, and tier 1 passed for the `TestBrokerRunCmd` tests.
The tier 1 tests of `internal/webstercli` were not run.

## Self-check

The three forks returned reports, saved as `round-1-fixer-report.lens-<lens>.md` beside this report.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings. It left F4, F6, F7 and F10's sets unchecked, within its call cap.
- fix-proposal, LOW, F4: a run whose result stays unreadable drops out of `Facts.Runs`, so a repeat gated start cannot join it and may start a duplicate. Deferred: the review's `fix` asks for the run to be left out, and keeping it listed with no result changes how a corrupt result reads, which is a decision for the parent.
- fix-proposal, LOW, F2: `loadRouting` still refuses a relaunch for a seed naming no embedded recipe. Deferred: the case needs a hand-edited seed, since `shedrun.WriteSeed` validates the name, and the refusal names a seed fault; the parent decides whether it is worth a split of `armAt`.

## Disputed

None.

## Deferred

- fix-proposal lens, LOW, F4 (listing a run whose result is unreadable): closes with the parent's decision on whether such a run stays in `Facts.Runs` with a nil result, or stays left out as the review's `fix` asks.
- fix-proposal lens, LOW, F2 (`loadRouting` on a relaunch for a seed naming no recipe): closes with the parent's decision on whether a relaunch skips routing, which means splitting `armAt`.

## Rulings

None.
