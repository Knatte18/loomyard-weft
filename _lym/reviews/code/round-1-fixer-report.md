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
---

# Round 1 fixer-report

## Changes

Commits, in order: `d3039bf50` and `4482db0cd` (F1), `792024af7` (F2), `2fd10745d` (F3), `a9954eab2` (F4).
The F1 work is two commits because the second restores steps a self-check fork found; it changes a file the first already changed.

- **F1.** Each dropped live check is a step of its file's kept flow again.
  - `TestGateTest_LiveFlowsOverOneHub`: the hub env module layering step; the untagged-and-prebuilding-tier step that strips an inherited prebuilt variable; the prebuilt export step (store entry under the content's name, same build reused, changed build a new entry, build directory removed, run directory beside the parent's).
    Each cleans up what it adds: the env files and `cmd/lym`.
    `scenarioHub.writeEnvFile` is back for them.
  - `TestGateTest_LiveFlowsOverOneHub`, from the fork finding: the shared build's env-module layering step, the broken env config refusal step and the standalone prebuilt export step.
  - `TestGateTest_DetachedRun_FrontLifeCycle`: the plan-edited-between-front-and-runner step, a `rig.step`, skipped under `posixOnly`.
  - `TestGateTest_DotnetBuildStep`: now three `f.step` steps: the existing one, the inert-only and empty diff run no build, and the empty diff with a `carry: false` tier that opts into the build.
  - The base step "a prebuilding tier whose targeted package's tests do not use the lym binary builds nothing" is not restored.
    The table row `PackagesWhoseTestsDoNotImportTheKit` over `invocationsUseLymBinary` in `internal/gatecli/tierrun_test.go` holds the same behaviour.
- **F2.** `endStrayLine` reads the process record and the line file only when the request was read and its verb is `verbCardVerify`.
  `gatecore.EndsStrayLine` is unchanged.
- **F3.** `TestStatusHeld`, `TestStatusWaits` and `TestStatusEnvelopes` are one table-driven `TestStatus`; every expected literal is as it was.
- **F4.** `TestPhaseText` is deleted; its two rows `TestDecideGoing` lacked (state plus tier plus line, all empty) are rows asserting `Going.Phase`.

Checks: `lym loom lint-comments` clean before each commit; `go vet ./internal/gatecli ./internal/gatecore` clean; `lym gate test --tier 0 ./internal/gatecore` and `--tier 1 ./internal/gatecli` over the three touched tests pass.

Red-checks, each by breaking the covered code, running the test through `lym gate test`, and restoring (`git diff` empty afterwards):

- `TestStatus/AWaitWithNoHostIsARunOnThisMachine`: dropped the host default in `gatecore.StatusWaits`; the row failed on `host`.
- `TestDecideGoing` rows `ARunNamingAStateATierAndALineJoinsAllThreeInThePhase` and `ACardLineWaitingForSlotsNamesTheLineInThePhase`: dropped `line` from `gatecore.PhaseText`; both failed on `Phase`.
  The all-empty row asserts an empty phase, which this break leaves unchanged; it pins the message text `()` over an empty phase and was not red-checked separately.
- Hub env module step: inverted `HasMachineLayer` in `configengine.LayerFile`; the step failed.
- Untagged-and-prebuilding step: dropped `gateslot.StripPrebuilt` in `run.go`; it failed.
- Prebuilt export step and standalone prebuilt export step: dropped the export in `gaterun/attempt.go` and `gatecli/tierrun.go`; both failed.
- Plan-edited step: made `cardMatches` always true; it failed.
- Dotnet inert-only and empty step: made a no-test shared-build tier `buildOnly` in `tiers.go`; it failed.
- Dotnet `carry: false` step: removed `tier.NoCarry` from the whole-run case in `tiers.go`; it failed.
- Shared build env-module step: swapped the order of the build's env and the call env in `build.go`; it failed.
- Broken env config step: renamed the refusal text in `run.go`; it failed.
- F2 added no test and changed no assertion.

## Self-check

Four forks ran and all four returned a report; their reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW: the card-verify-only rule lives in the `endStrayLine` guard and in `gatecore.EndsStrayLine`. Disputed, ground `every fix worse`: removing the guard brings back F2's premise, and moving the rule out of `EndsStrayLine` breaks its row `ATestRunHasNoLineToEnd` (`internal/gatecore/detach_test.go`) that F2's fix says to keep. No wrong behaviour today.
- fix-affected-set, MEDIUM: the base step "the shared build runs with the env module's variables over the inherited ones…" was not restored. Fixed as proposed in `4482db0cd`.
- fix-affected-set, LOW: the base step "a prebuilding tier outside every hub exports its own build path…" was not restored. Fixed in `4482db0cd`.
- fix-affected-set, LOW: the base step "a prebuilding tier whose targeted package's tests do not use the lym binary builds nothing" was not restored. Fixed differently: named as covered by `invocationsUseLymBinary`'s row `PackagesWhoseTestsDoNotImportTheKit`, not restored.
- fix-affected-set, unchecked: the many other base steps the review judged covered by gatecore rows or kept flows; I restored one more of them, the broken env config refusal, in `4482db0cd`, since no test held it.

## Disputed

None of the review's findings. The fix-proposal fork's LOW is disputed above.

## Deferred

None.

## Rulings

None.
