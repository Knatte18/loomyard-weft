---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: The proposed second sentence ran past the line limit, so it is written as two sentences with the same content.
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: The proposed sentence sits after the --no-build pair instead of between its two sentences, and is split in two to meet the line limit.
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1: `_lym/landing/summary.md` now says `**Door:** one-way` and `**Blast radius:** gate`.
- F2: the `ABuildThatCrashesTwiceFailsOnTheRerun` row of `TestRunBuild` runs `kill -ABRT $$`.
  Red-checked in tier0: with `exitCodeOf` put back in `attemptBuild` the row failed
  (exit 1 instead of 134, one run instead of two, no rerun announced).
  The break is restored.
  The unverified point on core dumps: the build's shell starts under a 1-byte core limit (`internal/gaterun/child_unix.go`).
- F3: the idle-host bound in the summary rests on the call's wall time.
- F4: `rerunCrashedBuild` prints a stderr line when the rerun cannot start.
- F5: `budgetRerun` reads the load before a re-run only when the first run was on this machine.
  The comments in `budget.go`, the package doc, `pattern/PATTERN-test-speed.md` and the summary say so.
- F6: the `RunnerCrash` and `Rerun` field docs cover the shared build.
- F7: `docs/dotnet-hub.md`, `docs/overview.md` and `internal/gateslot/template.yaml` state the crashed build's rerun.
- F8: the `TierExitCode` doc covers the build.
- F9: the two farm follow-up sentences are restored.

## Verify-gate repair

The verify command failed in `TestGateTest_PackageBudget`.
Its gate call read the real host load, 70% busy, so the expected budget finding became a `rerun-loaded` notice.
The load probe is now a field of `detachSeams`, production still reads `probeHostLoad`,
and the integration tests' gate helper sets none.
No assertion changed.
Tier1 over `gatecli` passed after the repair; the comment rewrap that followed was checked with `go vet`.

## Test runs

- Tier0 and tier1 over `gatecli`, `gaterun` and `gateslot` after the review fixes.
  Tier0 passed.
  Tier1 failed in `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/TheFarmGetsWhatItLacksOnceAndPassesBothTests`,
  where `dotnet` died of an Internal CLR error.
  That test passed when run again alone.
- Tier0 over `gatecli` and `gateslot` after the self-check fixes passed.
- `lym loom lint-comments` and `lym loom validate-description` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the summary's re-run cost: fixed.
- fix-consistency, LOW, the summary's "two shares": fixed.
- fix-consistency, LOW, package doc and PATTERN entry on the before-read: fixed.
- fix-consistency, LOW, the inline comment in `budgetRerun`: fixed.
- fix-proposal, MEDIUM, package doc and PATTERN entry on the before-read: fixed.
- fix-proposal, LOW, placement and length of the F7 sentence: fixed.
- fix-proposal, LOW, length of the F3 line: fixed.
- fix-affected-set, LOW, the summary's re-run cost: fixed.
- fix-affected-set, LOW, package doc and PATTERN entry on the before-read: fixed.
- fix-affected-set, LOW, `docs/overview.md` and `template.yaml` omit the rerun: fixed.

## Disputed

## Deferred

## Rulings
