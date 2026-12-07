---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The condition is the proposed one, but it reads a new `Claude.lymStateHome` field that the constructors fill from LYM_STATE_HOME, not `os.Getenv` at launch, so the test rows stay parallel instead of using t.Setenv"
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The assertion compares with the rig's state base, not `standalonestate.UserStateHome()` of the test process, since `lym area start` runs with the rig's own XDG_STATE_HOME"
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

# Round 1 fixer report

## What changed

- **F1.** A launch inside an area sets `XDG_STATE_HOME` only when the area's `LYM_STATE_HOME` is absolute.
  `claudeengine/doc.go` and `docs/area-contract.md` say so.
  New row `InsideAnAreaThatNamesNoLymStateBaseTheLinesLeaveTheStateHomeAlone`.
- **F2.** `accountEnv.statement` no longer exports the state home.
  `OpenLaunch` sets it on the fresh and resume claude commands alone.
  `TestOpenLaunch` had no in-area case, so one is added.
- **F3.** `TestSetEnv` asserts that `LYM_STATE_HOME` is unset.
- **F4.** `TestArea/StartBootsAServerInsideTheDomain` asserts the pane's `LYM_STATE_HOME`.
- **F5.** `TestPrepare_ExportsTheResolvedAccount` asserts that the shipped area config grants write on the exported directory.
- **F6, F7, F9.** The three docs name `LYM_STATE_HOME`.
- **F8.** Each write grant's directory is set to 0700 on every area start, existing ones included. No test is added.
- **Change description.** `_lym/landing/summary.md` states the F1, F2 and F8 behaviour; `lym loom validate-description` passes.

F1, F2 and F5 are one commit, followed by a comment-wrap commit under the same subject.

## Checks

- Tier 0 over `claudeengine`, `tmuxkit`, `areacli` and `standalonegeom`: 0 failed.
- `TestArea` at tier 2 passed on this machine with nothing skipped.
  The farm host skips it (its kernel has Landlock ABI 3).

## Red checks

- F1: with the condition also true for an empty base, the new row failed with `want no XDG_STATE_HOME`.
- F2: with the `OpenLaunch` line removed, the new `TestOpenLaunch` case failed on the fresh line's prefix.
- F3: with the `os.Unsetenv` line removed, `TestSetEnv` failed with `LYM_STATE_HOME still set to "/host/state"`.
- F4: with the supervisor passing a wrong state base, the pane-environment assertion failed.
- F5: with the template's grant path renamed, the in-area rows failed on `AreaWriteDirs()`.

Every break is restored; `git status` was clean afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the change description's Claude launch bullet was stale: fixed.
- fix-consistency, LOW, the change description omitted the 0700 mode: fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.
  It noted, outside the change set, that the operator login launch (`accountregistry.go`) sets no state home inside an area; not changed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
