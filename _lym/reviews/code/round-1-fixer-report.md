---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The test runs the production reporter under testing/synctest instead of a short quiet and repeat with an advancing fake clock and polling. With real timers the stage must be reported before a few-millisecond quiet timer fires, so a quiet-period line cannot be told apart from a repeat line."
  - id: F3
    disposition: fixed-differently
    reason: "Took the fix's alternative, dropping the testing.Testing() switch, and not the built-binary test. That test would wait out the production three-second quiet period in real time, which no field can shorten in a built binary."
  - id: F4
    disposition: fixed-differently
    reason: "Wrote plan-gates, not planglyph. The spec defines the word as naming what breaks if the change is wrong, and a reporter defect in internal/loomcli breaks validate-plan, which planglyph does not cover."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Reworded patternStage only. The rework read runs no subprocess: fabricengine.CommittedAnchoredFile reads through gitrepo.CurrentSHA and FileAtRevision, which are in-process go-git, so reworkHeadStage keeps its old wording."
  - id: F8
    disposition: fixed-differently
    reason: "Reports a stage of its own, card-fabric-reference and fabric-vocabulary-name checks, instead of formatChecksStage again, which would print the same line twice on a run with no type load."
---

## Changes

- F1 (`b01326217`): `internal/loomcli/validateprogress.go` is in `unboundedWaitFiles`, and `pattern/PATTERN-daemon-wakeups.md` lists the reporter.
- F2, F3, F7, F8 (`8baf8263b`):
  - F2: `TestStageReporter_NamesARunningStageOnItsTimersUntilTheRunEnds` asserts the quiet-period line, the repeat line and silence after the run ends.
    Fixed differently, see the reason above.
    Its sleeps needed an `allowedLongSleepers` entry in `cmd/lym/tiersleep_test.go`, recorded as a `Loosened-Check` trailer on the commit.
  - F3: `wireLightweight` always builds the reporter, and `stageReporter.start` writes nothing when stderr and stdout are one writer.
    `TestWireLightweight_FillsThePathsWithoutLoadingAnyConfig` asserts the reporter and its production durations, and the stage test gains a merged-writer row.
    Fixed differently: the proposed built-binary test was not written.
  - F7: the PATTERN stage says it reads through git.
    This commit also reworded the rework stage, and its message says both stages read through git; `ff020d47f` reverts the rework half.
  - F8: both format validations report the new stage after the type load. Fixed differently.
- F5 (`2d74ebbbf`): the slot-wait row asserts the scan-fallback stage.
- F6 (`08244d4fe`): `acquireSlot` names the bound only for an expired deadline and wraps other errors as `acquire a gate slot`.
- F7 follow-up (`ff020d47f`): `reworkHeadStage` is back to `read the plan committed at HEAD`.
- F4 (no commit): `_lym/landing/summary.md` names the blast radius `plan-gates`.
  Its stage list, reporter design decision and Tests section are updated for F2, F3, F5 and F8.
  `lym loom validate-description` passes.
- Gate repair (its own commit): the comment line check rejected an over-long line on `stageReporter.start` and a wrapped line on the timer test, both added in this round.
  Each is now one sentence per line.

Tests: tier0 passed over `internal/loomcli`, `internal/planglyph`, `internal/loomshed` and `cmd/lym`, again over `internal/loomshed` and `internal/loomcli` after the follow-up,
and over `internal/loomcli` after the gate repair.
No higher tier was run.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW, F7's rework stage claims a git subprocess it does not run: fixed as proposed (`ff020d47f`).
- fix-proposal, LOW, F4's blast radius `planglyph` is too narrow: fixed with an own change.
  The word is `plan-gates`, not the proposed `gates`, which also reads as the test gate.
- fix-affected-set: no findings.
  It left untraced whether the format-check and config stages spawn git, and the stage sequence of the `--part` path.

## Disputed

## Deferred

## Rulings
