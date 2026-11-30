---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed phrase `the landing rows refuse to build without them` is wrong for PR-Review, which builds without landing deps (internal/shedrecipe/entries_prreview.go, internal/landingshed/prreview.go:66). The two test comments in internal/loomcli name the ParentAlign and Finalize rows instead; the two shedrecipe comments are as proposed."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: disputed
    ground: premise false
    rebuttal: "The llm driver is a Claude strand in effect. Its model-spec is resolved through the registry, but its launch spec requires forks and background-wake, only the claude engine meets them, and a start on any other engine is refused before a strand exists."
    evidence:
      - internal/loomcli/driverspec.go:62
      - internal/loomcli/driverspec.go:63
      - internal/shuttleengine/claudeengine/capabilities.go:26
      - internal/shuttleengine/requires.go:157
      - internal/loomcli/start_driver_test.go:229
---

## Changes

- F1: the comment in `internal/loomcli/wiring.go` names `NewParentAlign` and `NewFinalize` as opening their fabric pair eagerly.
- F2 (fixed differently): comments in `internal/shedrecipe/entries_simple_test.go` name `NewParentAlign` and `ParentAlign`;
  those in `internal/loomcli/rownotice_test.go` and `wiring_test.go` name the ParentAlign and Finalize rows, not the proposed "landing rows".
- F3: the change description names both eager constructors; `lym loom validate-description` answered ok.
- F4: first applied to `docs/overview.md`, with a twin sentence in the `start` description, then reverted by a later commit after the self-check.
  The net change to `docs/overview.md` from this round is none.

`lym gate test` passed on `internal/loomcli` and `internal/shedrecipe`, and again on `internal/loomcli` after the last comment edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency 1 (`start.go` help still says "Claude strand"), MEDIUM: disputed, premise false; the driver is Claude in effect (see F4).
- fix-consistency 2 (change description omits the overview driver edits), LOW: fixed differently; the edits are reverted, so the description has nothing to add.
- fix-consistency 3 (`bootstrap.go` says "Claude driver"), LOW: disputed, premise false (see F4).
- fix-affected-set 1 (`start.go` help), LOW: disputed, premise false (see F4).
- fix-affected-set 2 (change description omits F4's edits), LOW: fixed differently, by the revert.
- fix-proposal 1 (F4 wording promises engines the driver cannot run on), MEDIUM: fixed as proposed, taking its dispute option.
- fix-proposal 2 ("landing rows refuse" is wrong for PR-Review), MEDIUM: fixed as proposed.

## Disputed

- premise false, F4: `driverSpec` sets `ForkSubagents` and requires background-wake (`internal/loomcli/driverspec.go:62-63`).
  Only `claudeengine` implements `Supports` (`internal/shuttleengine/claudeengine/capabilities.go:26`),
  and `checkRequirementsAtStart` refuses an engine that does not meet them (`internal/shuttleengine/requires.go:157`).
  `internal/loomcli/start_driver_test.go:229` pins the refusal.
- premise false, fix-consistency 1 and 3 and fix-affected-set 1: the same evidence.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
