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
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Code review round 1, fixer report

## Changes

- F1: the forgotten-draft stencil and `actionNoticeLine` leave the release to whoever the `release-draft` row names.
  From the self-check, the stencil also has the orch name a waiting draft the operator must release, unless the line says they have been told.
- F2: the one-hour cut-off applies to done actions only.
  The premise about `IsZero` holds: `Reports` copies `ActionSettled` for every done action.
  The package doc names no age, so it is unchanged.
- F3: `holdJob` runs ahead of the first `heedStop`.
  `holdNamedJobPlatform` off Windows holds nothing, so Linux is unchanged.
  Nothing was run on Windows.
- F4: past `reexecBound`, `outcomeOf` reads no script settings.
- F5: the three running-action refusals name `lym action stop <slug>`.
- F6: the operator-release stencil says to name the cause in the report of the item.
- F7: the `PATTERN-action-scripts` entry and the background summary name the stop and the reports, shortened to fit the entry cap.
- F8: the stop verb prints no `stopped_by`.
- F9: the start line says the run started.

The `Loosened-Check:` line for the changed `TestActionReports_TellEachStateOnce` row is on the last commit.

Red-check of `TestActionReports_TellEachStateOnce`, tier0:

- With the cut-off applied to every status, `FailedOfAnOperatorsScriptLongAgoIsStillTold` failed with no failed-action line and no knock-off.
- With the cut-off for done actions pushed out to 100 hours, `ADoneActionSettledLongAgoIsNoNews` failed with one notice.

`lym gate test --guards` passed over the changed Go packages, and again over `contracts/stencils` and `internal/pattern` after the self-check changes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the F7 entry dropped "the prime's" before the dobby): fixed.
- fix-proposal, MEDIUM (the operator may never hear of a draft at `halts`): fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
